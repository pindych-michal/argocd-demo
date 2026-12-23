# Top 30 problemów z podami — troubleshooting i naprawa (EX280)

> Zasada nr 1 na egzaminie: **90% diagnozy to `oc describe pod` (sekcja Events) + `oc logs --previous`**.
> Zasada nr 2: **jeśli podów w ogóle nie ma — problem jest poziom wyżej, na ReplicaSet** (`oc describe rs`).

---

## Uniwersalny algorytm troubleshootingu (zawsze ta sama kolejność)

```bash
# KROK 1 — jaki jest status?
oc get pods -o wide                      # STATUS, READY, RESTARTS, na którym node

# KROK 2 — dlaczego? (najważniejsza komenda diagnostyczna)
oc describe pod <pod>                    # sekcja Events na dole + Last State / Exit Code

# KROK 3 — co mówi aplikacja?
oc logs <pod> [-c <container>]           # bieżąca instancja
oc logs <pod> --previous                 # POPRZEDNIA instancja (po crashu — kluczowe!)

# KROK 4 — podów nie ma wcale? Zejdź na poziom kontrolera
oc get deployment,rs                     # DESIRED vs CURRENT
oc describe rs <najnowszy-rs>            # Events: FailedCreate (quota / SCC / brak SA)

# KROK 5 — obraz całego namespace
oc get events --sort-by=.lastTimestamp

# KROK 6 — wejście do środka
oc rsh <pod>                             # shell w działającym podzie
oc debug <pod>                           # kopia poda z shellem (działa też dla crashujących)
oc debug deployment/<app>                # kopia z template — bez probe'ów i labeli
```

Przydatny one-liner na exit code ostatniego crashu:

```bash
oc get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState}'
```

### Znaczenie exit code'ów (Last State: Terminated)

| Exit Code | Znaczenie | Typowa przyczyna |
|---|---|---|
| 0 | Completed | proces skończył się poprawnie — obraz nie jest długodziałający (problem 11) |
| 1 | Error | błąd aplikacji — czytaj `logs --previous` (problem 10) |
| 126 / 127 | command | polecenie nie istnieje / brak uprawnień do wykonania (problem 12) |
| 137 | SIGKILL | OOMKilled (limit pamięci) albo kill po nieudanej liveness probe (13, 18) |
| 143 | SIGTERM | graceful shutdown — zwykle celowy restart |

---

## Tabela decyzyjna: co widzisz → gdzie patrzeć → który problem

| Co widzisz | Pierwsza komenda | Problemy # |
|---|---|---|
| `Pending` | `oc describe pod` → Events | 1–5 |
| `ErrImagePull` / `ImagePullBackOff` | `oc describe pod` | 6–7 |
| `CreateContainerConfigError` | `oc describe pod` | 8–9 |
| `ContainerCreating` (długo) | `oc describe pod` → FailedMount | 30 |
| `CrashLoopBackOff` | `oc logs --previous` + Exit Code | 10–13, 16, 18 |
| `Init:Error` / `Init:CrashLoopBackOff` | `oc logs <pod> -c <init>` | 14 |
| `Running` ale `0/1` (Not Ready) | `oc describe pod` + `oc get endpoints` | 17 |
| `Running`, RESTARTS rośnie | `oc describe pod` → Last State | 13, 18 |
| **Podów brak w ogóle** | `oc get rs` + `oc describe rs` | 15, 27, 28, 29 |
| `Evicted` | `oc describe pod` | 19 |
| Pod OK, ale usługa nie działa | endpoints → svc → route → netpol | 20–26 |

Kluczowy sygnał diagnostyczny przy problemach sieciowych:

- **`connection refused`** = pakiet doszedł, ale nikt nie słucha → brak endpointów (readiness), zły `targetPort`
- **`timeout`** = pakiet zdropowany po drodze → **NetworkPolicy**

---

# SEKCJA A — Pod wisi w `Pending` (scheduling i storage)

---

## 1. Pending — Insufficient cpu / memory

**Problem:** Scheduler nie znajduje node'a z wystarczającymi wolnymi zasobami — suma `requests` istniejących podów + nowego poda przekracza allocatable.

**Objaw:**
```
NAME    READY   STATUS    RESTARTS   AGE
app-1   0/1     Pending   0          3m
```

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1
# Events:
#   Warning  FailedScheduling  0/1 nodes are available: 1 Insufficient cpu.
#   preemption: 0/1 nodes are available: 1 No preemption victims found...

# Ile pod żąda?
oc get pod app-1 -o yaml | grep -A6 resources:

# Ile node ma wolne?
oc describe node <node> | grep -A8 "Allocated resources"
```

**Naprawa:**
```bash
oc set resources deployment/app --requests=cpu=100m,memory=128Mi
# ewentualnie: zmniejsz replicas
oc scale deployment/app --replicas=1
```

**Pułapka egzaminacyjna:** wysokie `requests` mógł wstrzyknąć **LimitRange** (`defaultRequest`), a nie deployment. Sprawdź `oc describe limitrange` w namespace, zanim zaczniesz edytować deployment.

---

## 2. Pending — nodeSelector nie pasuje do żadnego node'a

**Problem:** Pod ma `nodeSelector` (lub node affinity), którego żaden node nie spełnia.

**Objaw / Events:**
```
Warning  FailedScheduling  0/1 nodes are available:
1 node(s) didn't match Pod's node affinity/selector.
```

**Ścieżka troubleshootingu:**
```bash
oc get pod app-1 -o yaml | grep -A3 nodeSelector
oc get nodes --show-labels          # czy jakikolwiek node ma ten label?
```

**Naprawa** (jedno z dwóch — zależnie od intencji zadania):
```bash
# (a) dodaj label na node
oc label node <node> disk=ssd

# (b) popraw/usuń selector w deploymencie
oc edit deployment/app     # spec.template.spec.nodeSelector
```

**Pułapka egzaminacyjna:** selector może być ukryty **na poziomie namespace** — adnotacja `openshift.io/node-selector` na projekcie dokleja się do każdego poda. Deployment wygląda czysto, a pod i tak wisi:
```bash
oc get project <ns> -o yaml | grep node-selector
```

---

## 3. Pending — taint bez toleracji

**Problem:** Node ma taint z efektem `NoSchedule`/`NoExecute`, a pod nie ma pasującej toleracji.

**Objaw / Events:**
```
Warning  FailedScheduling  0/1 nodes are available:
1 node(s) had untolerated taint {env: prod}.
```

**Ścieżka troubleshootingu:**
```bash
oc describe node <node> | grep -i taint
# Taints:  env=prod:NoSchedule
oc get pod app-1 -o yaml | grep -A6 tolerations
```

**Naprawa** (zależnie od zadania):
```bash
# (a) dodaj tolerację (oc edit deployment/app):
#   spec.template.spec.tolerations:
#   - key: env
#     operator: Equal
#     value: prod
#     effect: NoSchedule

# (b) albo zdejmij taint — składnia z myślnikiem na końcu:
oc adm taint nodes <node> env=prod:NoSchedule-
```

**Pułapka egzaminacyjna:** toleracja **nie przyciąga** — tylko znosi odpychanie. Jeśli zadanie brzmi „pod MA działać na node X", potrzebujesz **toleracji + nodeSelector** (triada repel/permit/attract).

---

## 4. Pending — niezbindowany PVC

**Problem:** Pod montuje PVC, który sam wisi w `Pending` — scheduler nie ma gdzie go umieścić.

**Objaw / Events:**
```
Warning  FailedScheduling  0/1 nodes are available:
pod has unbound immediate PersistentVolumeClaims.
```

**Ścieżka troubleshootingu:**
```bash
oc get pvc
# NAME   STATUS    VOLUME   CAPACITY   STORAGECLASS
# data   Pending
```
→ problem poda jest **objawem wtórnym** — diagnozuj PVC (problem 5).

**Naprawa:** napraw PVC; pod wystartuje sam, gdy PVC przejdzie w `Bound` (scheduler ponawia).

---

## 5. PVC wisi w Pending

**Problem:** PVC nie znajduje pasującego PV (static) albo provisioner nie tworzy wolumenu (dynamic).

**Ścieżka troubleshootingu:**
```bash
oc describe pvc data
# Events (warianty):
#   no persistent volumes available for this claim and no storage class is set
#   waiting for first consumer to be created before binding
#   storageclass.storage.k8s.io "xyz" not found

oc get pv                 # czy jest kandydat: Available, capacity >= żądanie?
oc get storageclass       # która jest (default)?
```

Kryteria bindu static PV↔PVC — **wszystkie naraz**: `capacity` PV ≥ żądanie PVC, `accessModes` PV zawiera tryb z PVC, `storageClassName` identyczne po obu stronach.

**Naprawa:**
```bash
# static: utwórz pasujący PV albo popraw PVC
# UWAGA: spec PVC jest immutable (poza rozmiarem) — usuń i utwórz ponownie
oc delete pvc data && oc apply -f pvc.yaml
```

**Pułapki egzaminacyjne:**
- Static binding na klastrze z default StorageClass: **PVC musi mieć jawnie `storageClassName: ""`** — pominięcie pola powoduje dynamiczny provisioning zamiast bindu do Twojego PV.
- `waiting for first consumer to be created before binding` przy LVMS/topolvm to **NIE błąd** — `WaitForFirstConsumer` binduje dopiero, gdy powstanie pod używający PVC. Utwórz poda i sprawdź ponownie.

---

# SEKCJA B — Problemy z obrazem

---

## 6. ErrImagePull / ImagePullBackOff — zła nazwa lub tag obrazu

**Problem:** Literówka w nazwie/tagu, nieistniejący tag, zły rejestr.

**Objaw:**
```
NAME    READY   STATUS             RESTARTS
app-1   0/1     ImagePullBackOff   0
```

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1
# Events:
#   Failed to pull image "nginx:latst": ... manifest unknown
#   albo: repository does not exist or may require authorization

# Jaki obraz jest faktycznie w spec?
oc get pod app-1 -o jsonpath='{.spec.containers[0].image}{"\n"}'
```

**Naprawa:**
```bash
oc set image deployment/app <nazwa-kontenera>=nginx:1.25
oc get pods -w        # nowy RS, stary pod znika
```

**Pułapka egzaminacyjna:** nazwę kontenera (nie poda!) do `oc set image` odczytasz z `oc get deployment app -o jsonpath='{.spec.template.spec.containers[*].name}'`.

---

## 7. ImagePullBackOff — prywatny rejestr, brak pull secret

**Problem:** Obraz istnieje, ale rejestr wymaga uwierzytelnienia.

**Objaw / Events:**
```
Failed to pull image "registry.example.com/team/app:1.0":
... unauthorized: authentication required
(albo: pull access denied)
```

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1                       # komunikat unauthorized vs manifest unknown
oc get sa default -o yaml | grep -A3 imagePullSecrets   # czy SA ma podpięty secret?
oc get secrets | grep dockerconfigjson
```

**Naprawa:**
```bash
oc create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=haslo

# podepnij do SA używanego przez pody (zwykle default):
oc secrets link default regcred --for=pull

# istniejące pody nie ponowią pulla z nowym secretem — wymuś nowe:
oc rollout restart deployment/app
```

**Pułapka egzaminacyjna:** `unauthorized` = auth (pull secret); `manifest unknown` = zła nazwa/tag (problem 6). Nie myl tych dwóch — naprawa jest zupełnie inna.

---

# SEKCJA C — Kontener nie startuje albo crashuje

---

## 8. CreateContainerConfigError — brak ConfigMap

**Problem:** Pod odwołuje się (env / envFrom) do ConfigMapy, która nie istnieje albo nie ma żądanego klucza.

**Objaw:**
```
NAME    READY   STATUS                       RESTARTS
app-1   0/1     CreateContainerConfigError   0
```

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1
# Events:
#   Error: configmap "app-config" not found
#   albo: couldn't find key DB_HOST in ConfigMap ns/app-config

oc get cm                                        # jak nazywa się istniejąca CM?
oc get pod app-1 -o yaml | grep -B2 -A4 -E "configMapRef|configMapKeyRef"
```

**Naprawa:**
```bash
oc create configmap app-config --from-literal=DB_HOST=db.database.svc.cluster.local
```
Kubelet ponawia start automatycznie — pod podniesie się sam, bez restartu deploymentu.

**Pułapka egzaminacyjna:** env z CM jest wstrzykiwane **tylko przy starcie kontenera**. Jeśli później zmienisz wartość w CM, działający pod jej nie zobaczy — potrzebny `oc rollout restart deployment/app`.

---

## 9. CreateContainerConfigError — brak Secretu / brak klucza

**Problem:** Jak wyżej, ale dotyczy Secretu.

**Objaw / Events:**
```
Error: secret "db-secret" not found
albo: couldn't find key password in Secret ns/db-secret
```

**Ścieżka troubleshootingu:**
```bash
oc get secret
oc describe secret db-secret        # pokazuje NAZWY kluczy i rozmiary (nie wartości)
oc extract secret/db-secret --to=-  # podgląd zdekodowanych wartości
```

**Naprawa:**
```bash
# brak secretu:
oc create secret generic db-secret --from-literal=password=redhat123

# secret jest, brak klucza — przebuduj (UWAGA: replace nadpisuje CAŁY obiekt,
# więc podaj wszystkie klucze, które mają zostać):
oc create secret generic db-secret \
  --from-literal=password=redhat123 --from-literal=user=app \
  --dry-run=client -o yaml | oc replace -f -
```

**Pułapka egzaminacyjna:** wolumen z nieistniejącym Secretem/CM daje inny objaw — pod wisi w `ContainerCreating` z eventem `FailedMount: secret "x" not found`, a nie `CreateContainerConfigError`. Env → ConfigError; volume → FailedMount.

---

## 10. CrashLoopBackOff — aplikacja pada przy starcie

**Problem:** Kontener startuje i natychmiast kończy się błędem (exit 1); kubelet restartuje z rosnącym backoffem.

**Objaw:**
```
NAME    READY   STATUS             RESTARTS      AGE
app-1   0/1     CrashLoopBackOff   5 (40s ago)   4m
```

**Ścieżka troubleshootingu (kolejność ma znaczenie):**
```bash
oc logs app-1 --previous      # NAJWAŻNIEJSZE — logi instancji, która padła
oc logs app-1                 # bieżąca próba (często pusta / identyczna)
oc describe pod app-1         # Last State: Terminated, Exit Code: 1, Reason: Error
```
Typowe znaleziska w logach: brak zmiennej środowiskowej, brak połączenia z bazą, zły plik konfiguracyjny.

**Naprawa — zależna od logów, np.:**
```bash
oc set env deployment/app DB_HOST=db.database.svc.cluster.local
oc set env deployment/app --from=configmap/app-config
oc set env deployment/app --from=secret/db-secret
```

**Pułapka egzaminacyjna:** jeśli `oc logs` zwraca pustkę, a `--previous` też — kontener padł **przed** wystartowaniem procesu aplikacji → patrz Exit Code w `describe` (126/127 = problem 12, permission denied w logach = problem 16).

---

## 11. CrashLoopBackOff z Exit Code 0 — obraz nie jest długodziałający

**Problem:** Ktoś zrobił Deployment z obrazu, którego proces kończy się natychmiast (np. `ubi9/ubi` — bash bez TTY wychodzi od razu). `restartPolicy: Always` → pętla restartów mimo braku błędu.

**Objaw:**
```bash
oc describe pod app-1
# Last State: Terminated
#   Reason:    Completed
#   Exit Code: 0
```
Status krąży: `Completed` → `CrashLoopBackOff`.

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1                    # Exit Code 0 + Completed = to nie błąd aplikacji
oc image info registry.access.redhat.com/ubi9/ubi   # co jest w Entrypoint/Cmd?
```

**Naprawa:**
```bash
# doraźnie — daj procesowi coś do roboty:
oc create deployment test --image=registry.access.redhat.com/ubi9/ubi -- sleep infinity

# w istniejącym deploymencie (oc edit):
#   spec.template.spec.containers[0].command: ["sleep","infinity"]
```

**Pułapka egzaminacyjna:** Exit Code 0 w pętli restartów to sygnatura „zły typ obrazu / brak długodziałającego procesu", nie „napraw aplikację". Do zadań jednorazowych służy Job/CronJob (`restartPolicy: OnFailure/Never`), nie Deployment.

---

## 12. RunContainerError — złe command / args

**Problem:** `command`/`args` w spec wskazują nieistniejący plik wykonywalny albo plik bez prawa wykonania.

**Objaw / Events:**
```
Error: failed to create containerd task: ... exec: "npm strat":
executable file not found in $PATH
```
Status: `RunContainerError` / `StartError` albo CrashLoop z Exit Code 127 (not found) / 126 (permission).

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1
oc get pod app-1 -o yaml | grep -A5 -E "command|args"
oc image info <obraz>          # oryginalny Entrypoint/Cmd obrazu
```

**Naprawa:**
```bash
oc edit deployment/app         # popraw command/args
```

**Pułapka egzaminacyjna:** `command` **nadpisuje** ENTRYPOINT obrazu, `args` nadpisuje CMD. Najczęstszy błąd w zadaniach: literówka albo `command` które unieważnia entrypoint obrazu — czasem naprawą jest **usunięcie** pola `command`, nie jego edycja.

---

## 13. OOMKilled — Exit Code 137

**Problem:** Kontener przekroczył `limits.memory`; kernel zabija proces (SIGKILL).

**Objaw:**
```bash
oc describe pod app-1
# Last State: Terminated
#   Reason:    OOMKilled
#   Exit Code: 137
```
RESTARTS rośnie; między restartami pod bywa chwilowo `Running`.

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1 | grep -A5 "Last State"
oc get pod app-1 -o yaml | grep -A8 resources:
oc adm top pod app-1                 # bieżące zużycie (wymaga metrics)
oc describe limitrange               # czy limit wstrzyknął LimitRange?
```

**Naprawa:**
```bash
oc set resources deployment/app --limits=memory=512Mi --requests=memory=256Mi
```

**Pułapka egzaminacyjna:** **CPU jest kompresowalne → throttling, nigdy kill. Pamięć jest niekompresowalna → OOMKill (137).** Jeśli aplikacja „zwalnia", to CPU limit; jeśli „umiera", to memory limit. Exit 137 bez `Reason: OOMKilled` może też oznaczać kill po liveness probe (problem 18) — `describe` rozstrzyga.

---

## 14. Init:Error / Init:CrashLoopBackOff — pada init container

**Problem:** Init container kończy się błędem, więc główne kontenery nigdy nie startują.

**Objaw:**
```
NAME    READY   STATUS                  RESTARTS
app-1   0/1     Init:CrashLoopBackOff   4
```
(albo `Init:0/1` wiszące w nieskończoność — init czeka na coś, co nie nadchodzi)

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1                     # sekcja "Init Containers" — nazwa + stan
oc logs app-1 -c <nazwa-init-kontenera>   # logi WYMAGAJĄ -c, bo domyślnie leci main
```

**Naprawa:** zależnie od logów — najczęściej init czeka na usługę (np. `until nslookup db; do sleep 2; done`), więc naprawą jest uruchomienie/naprawa tej usługi, nie samego init containera.

**Pułapka egzaminacyjna:** `oc logs <pod>` bez `-c` pokazuje główny kontener, który jeszcze **nie istnieje** — dostaniesz błąd lub pustkę. Zawsze `-c` z nazwą z `describe`.

---

# SEKCJA D — SCC i bezpieczeństwo

---

## 15. Podów brak w ogóle — FailedCreate: „unable to validate against any SCC"

**Problem:** Pod deklaruje wymagania (np. `runAsUser: 0`, hostPath, privileged), których nie dopuszcza żadna SCC dostępna dla ServiceAccounta. Admission odrzuca poda **zanim powstanie** — dlatego `oc get pods` nic nie pokazuje.

**Objaw:**
```bash
oc get deployment app     # READY 0/1
oc get rs                  # DESIRED 1, CURRENT 0   ← czerwona lampka
```

**Ścieżka troubleshootingu:**
```bash
oc describe rs <najnowszy-rs>
# Events:
#   Warning  FailedCreate  Error creating: pods "app-xxx" is forbidden:
#   unable to validate against any security context constraint:
#   [provider "restricted-v2": .containers[0].runAsUser: Invalid value: 0:
#    must be in the ranges: [1000670000, 1000679999]]

# która SCC by to przyjęła / czy SA ma dostęp:
oc get deployment app -o yaml | oc adm policy scc-subject-review -f -
```

**Naprawa (jeśli aplikacja faktycznie wymaga roota):**
```bash
oc create sa app-sa
oc adm policy add-scc-to-user anyuid -z app-sa
oc set serviceaccount deployment/app app-sa
# kontroler ponawia tworzenie sam; można przyspieszyć:
oc rollout restart deployment/app
```

**Pułapki egzaminacyjne:**
- Nigdy `add-scc-to-user` na użytkownika/grupę developerów — zawsze przez **dedykowany SA** przypięty do workloadu.
- Pody tworzone przez kontroler ocenia się **tylko po SA**; pody z `oc run` — po użytkowniku **i** SA. Ten sam YAML może przejść z `oc run` u admina, a polec w Deploymencie.

---

## 16. CrashLoopBackOff — Permission denied (obraz zakłada roota, dostał losowy UID)

**Problem:** Obraz nie deklaruje jawnie `runAsUser`, więc `restricted-v2` **przyjmuje** poda i przydziela losowy UID z zakresu namespace. Aplikacja (klasyk: standardowy `nginx`) próbuje pisać w katalogach należących do roota → crash. Różnica vs problem 15: tam pod nie powstaje wcale; tu powstaje i pada.

**Objaw:**
```bash
oc logs app-1
# nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

**Ścieżka troubleshootingu:**
```bash
oc logs app-1 --previous
oc get pod app-1 -o yaml | grep "openshift.io/scc"     # adnotacja: która SCC przyjęła poda
#   openshift.io/scc: restricted-v2
oc get pod app-1 -o jsonpath='{.spec.containers[0].securityContext.runAsUser}{"\n"}'
#   1000670000  ← losowy UID, nie 0
```

**Naprawa (kolejność preferencji na egzaminie):**
```bash
# (a) NAJLEPIEJ: obraz kompatybilny z OpenShift — toleruje dowolny UID:
oc set image deployment/app nginx=nginxinc/nginx-unprivileged:latest
# pamiętaj: słucha na 8080, nie 80 → popraw containerPort/targetPort!

# (b) jeśli zadanie każe uruchomić ten obraz: anyuid przez SA (jak w problemie 15)
```

**Pułapka egzaminacyjna:** adnotacja `openshift.io/scc` na podzie mówi, **która SCC go przyjęła** — pierwsza rzecz do sprawdzenia przy każdym „permission denied" w kontenerze.

---

# SEKCJA E — Sondy i cykl życia

---

## 17. Readiness probe pada — Running, ale 0/1 i brak ruchu

**Problem:** Kontener żyje, ale readiness probe nie przechodzi → pod nie trafia do EndpointSlice → Service nie ma dokąd kierować ruchu.

**Objaw:**
```
NAME    READY   STATUS    RESTARTS
app-1   0/1     Running   0
```
Klient przez Service dostaje **connection refused** (brak endpointów).

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1
# Events:
#   Warning  Unhealthy  Readiness probe failed: HTTP probe failed with statuscode: 404
#   (albo: dial tcp ...:8080: connect: connection refused)

oc get endpoints app          # ENDPOINTS: <none>  ← dowód
oc get pod app-1 -o yaml | grep -A8 readinessProbe

# test ręczny tego, co sprawdza sonda:
oc rsh app-1 curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthz
```

**Naprawa:**
```bash
# zła ścieżka/port sondy:
oc set probe deployment/app --readiness --get-url=http://:8080/health --initial-delay-seconds=5
# albo napraw aplikację/endpoint, który sonda odpytuje
```

**Pułapka egzaminacyjna:** readiness **nie restartuje** poda — tylko wyłącza go z ruchu. Łańcuch diagnozy: `READY 0/1` → `Unhealthy` w Events → `endpoints: <none>` → connection refused u klienta. Umiej go wyrecytować w obie strony.

---

## 18. Liveness probe pada — pętla restartów zdrowej aplikacji

**Problem:** Liveness probe źle skonfigurowana (zły port/ścieżka, za krótki `initialDelaySeconds`) → kubelet zabija kontener, który był zdrowy.

**Objaw:**
```bash
oc describe pod app-1
# Warning  Unhealthy  Liveness probe failed: Get "http://10.x.x.x:8081/live": connection refused
# Normal   Killing    Container app failed liveness probe, will be restarted
```
RESTARTS rośnie; `logs --previous` pokazuje normalnie działającą aplikację (brak błędów!).

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1 | grep -B2 -A2 -i liveness
oc logs app-1 --previous            # aplikacja zdrowa? → wina sondy, nie aplikacji
oc get pod app-1 -o yaml | grep -A8 livenessProbe
```

**Naprawa:**
```bash
oc set probe deployment/app --liveness --get-url=http://:8080/live \
  --initial-delay-seconds=30 --period-seconds=10 --failure-threshold=3
# albo usuń wadliwą sondę:
oc set probe deployment/app --liveness --remove
```

**Pułapka egzaminacyjna:** wolno startująca aplikacja + krótki `initialDelaySeconds` = pod **nigdy** nie wstanie (kill przed gotowością, w kółko). Sygnatura: czyste logi + `Killing ... failed liveness probe`. Exit Code też będzie 137 (SIGKILL) — nie myl z OOM: tu `Reason` to `Error`, przy OOM jest `OOMKilled`.

---

## 19. Pod Evicted — node pod presją zasobów

**Problem:** Kubelet eksmituje pody, gdy node'owi kończy się pamięć lub ephemeral-storage.

**Objaw:**
```bash
oc get pods
# app-1   0/1   Evicted   0
oc describe pod app-1
# Status:  Failed
# Reason:  Evicted
# Message: The node was low on resource: ephemeral-storage.
```

**Ścieżka troubleshootingu:**
```bash
oc describe pod app-1                       # Message mówi KTÓRY zasób
oc describe node <node> | grep -A6 Conditions   # MemoryPressure / DiskPressure = True?
oc get events --sort-by=.lastTimestamp | grep -i evict
```

**Naprawa:**
```bash
# eksmitowane pody nie znikają same — posprzątaj:
oc delete pod --field-selector=status.phase==Failed

# zapobiegawczo: limity na ephemeral-storage / pamięć, mniejsze logi,
# emptyDir z sizeLimit; kontroler i tak już utworzył zastępcze pody gdzie indziej
```

**Pułapka egzaminacyjna:** `Evicted` to stan **przeszły** — nowy pod zwykle już działa obok. Zadanie „usuń failed pody w namespace" = `--field-selector=status.phase==Failed`.

---

# SEKCJA F — Pod działa, ale sieć nie (Service / NetworkPolicy / DNS)

---

## 20. Service bez endpointów — selector nie pasuje do labeli podów

**Problem:** Selector Service'u nie łapie żadnego poda, mimo że pody są Ready.

**Objaw:** aplikacja niedostępna przez Service; connection refused / brak odpowiedzi.

**Ścieżka troubleshootingu:**
```bash
oc get endpoints app
# NAME   ENDPOINTS
# app    <none>          ← mimo że pody działają!

oc get svc app -o yaml | grep -A4 selector:
oc get pods --show-labels

# szybki test: czy selector cokolwiek łapie?
oc get pods -l app=frontend
# No resources found  ← dowód winy selectora
```

**Naprawa:**
```bash
# (a) popraw selector Service'u:
oc set selector service app app=web

# (b) albo popraw labele — na TEMPLATE deploymentu (oc edit),
#     nie na żywym podzie (nowe pody by ich nie miały):
oc edit deployment/app    # spec.template.metadata.labels
```

**Pułapka egzaminacyjna:** `oc label pod app-1 app=web` „naprawia" tylko do pierwszego restartu poda. Labele zawsze przez `spec.template.metadata.labels` deploymentu.

---

## 21. Zły targetPort — endpointy są, ale connection refused

**Problem:** Service kieruje ruch na port, na którym aplikacja **nie słucha**.

**Objaw:** `oc get endpoints app` pokazuje adresy, ale klient dostaje connection refused.

**Ścieżka troubleshootingu:**
```bash
oc get svc app -o yaml | grep -B1 -A3 targetPort
oc get pod app-1 -o yaml | grep containerPort

# na czym aplikacja NAPRAWDĘ słucha:
oc rsh app-1 curl -s localhost:8080 && echo "słucha na 8080"
oc rsh app-1 curl -s localhost:80   # refused → nie słucha na 80

# test przez Service z poda-narzędzia:
oc run tmp --rm -it --image=registry.access.redhat.com/ubi9/ubi -- \
  curl -sv --max-time 5 http://app:80/
```

**Naprawa:**
```bash
oc patch svc app -p '{"spec":{"ports":[{"port":80,"targetPort":8080}]}}'
# albo oc edit svc app
```

**Pułapka egzaminacyjna:** `containerPort` w spec poda jest **czysto informacyjny** — nie otwiera ani nie blokuje niczego. Prawdę mówi proces w kontenerze, nie YAML. Klasyk: nginx-unprivileged słucha na 8080, a Service ma targetPort 80.

---

## 22. NetworkPolicy blokuje ruch — timeout zamiast odpowiedzi

**Problem:** W namespace istnieje NetworkPolicy wybierająca pod docelowy, a ruch klienta nie pasuje do żadnej reguły `ingress` → pakiety są **dropowane**.

**Objaw — sygnatura odróżniająca od wszystkich poprzednich:**
```bash
oc run tmp --rm -it --image=registry.access.redhat.com/ubi9/ubi -- \
  curl -sv --max-time 5 http://app.projekt-b.svc.cluster.local:8080/
# ... wisi ...
# curl: (28) Connection timed out        ← TIMEOUT, nie refused!
```

**Ścieżka troubleshootingu:**
```bash
oc get networkpolicy -n projekt-b
oc describe networkpolicy allow-frontend -n projekt-b
# sprawdź po kolei:
#  1. podSelector — czy łapie pod docelowy?
#  2. ingress.from — namespaceSelector / podSelector (pamiętaj: AND wewnątrz
#     jednego elementu from, OR między elementami)
#  3. ports — czy port się zgadza?

oc get ns --show-labels          # czy namespace klienta ma wymagany label?
oc get pods --show-labels        # czy pod klienta ma wymagany label?
```

**Naprawa:**
```bash
# najczęściej: brakujący label na namespace/podzie klienta
oc label namespace projekt-a team=frontend
# albo dodaj regułę allow / popraw politykę (oc edit networkpolicy ...)
```

**Pułapki egzaminacyjne:**
- **refused = brak endpointów lub zły port; timeout = NetworkPolicy DROP.** To najszybszy klasyfikator problemu sieciowego na egzaminie.
- Reguła ingress **bez pola `from`** = wpuszcza wszystkich (na podane porty). Pusta lista `from: []` ≠ brak pola. Odwrotnie niż intuicja.

---

## 23. DNS w podzie — „Name or service not known"

**Problem:** Aplikacja nie rozwiązuje nazwy usługi — prawie zawsze dlatego, że usługa jest w **innym namespace**, a użyto krótkiej nazwy.

**Objaw (logi aplikacji):**
```
getaddrinfo ENOTFOUND db
albo: could not translate host name "db" to address
```

**Ścieżka troubleshootingu:**
```bash
oc rsh app-1
  cat /etc/resolv.conf
  # search projekt-a.svc.cluster.local svc.cluster.local cluster.local
  #        ^^^^^^^^^ krótkie nazwy rozwiązują się TYLKO w tym namespace

  nslookup db                                  # NXDOMAIN, jeśli db jest gdzie indziej
  nslookup db.database.svc.cluster.local       # działa → diagnoza gotowa
```

**Naprawa:**
```bash
# popraw config aplikacji na FQDN:
oc set env deployment/app DB_HOST=db.database.svc.cluster.local

# elegancka alternatywa — lokalny alias przez ExternalName:
oc create service externalname db --external-name=db.database.svc.cluster.local
```

**Pułapka egzaminacyjna:** wzorzec FQDN to `<service>.<namespace>.svc.cluster.local`. `nslookup` krótkiej nazwy z poda w złym namespace to najszybszy dowód w tej klasie problemów.

---

# SEKCJA G — Route

---

## 24. Route zwraca 503 — „Application is not available"

**Problem:** Router przyjął żądanie, ale nie ma zdrowego backendu. Diagnoza to łańcuch **Route → Service → Endpoints → Pod** — idź po nim, aż znajdziesz zerwane ogniwo.

**Objaw:** przeglądarka/curl pokazują stronę routera „Application is not available" (HTTP 503).

**Ścieżka troubleshootingu:**
```bash
oc get route app
# HOST                       SERVICES   PORT
# app.apps.m1.local.net      app        8080

oc describe route app        # czy Service o tej nazwie ISTNIEJE? jaki targetPort?
oc get svc app               # ogniwo 2
oc get endpoints app         # ogniwo 3 — <none> → wróć do problemów 17/20
oc get pods                  # ogniwo 4 — Ready?
```

**Naprawa (wg zerwanego ogniwa):**
```bash
# route wskazuje złą usługę / port — najszybciej od zera:
oc delete route app
oc expose service app --port=8080
```

**Pułapka egzaminacyjna:** jeśli Service ma **nazwane** porty, `targetPort` route'a może używać nazwy (`web`) albo numeru — literówka w nazwie daje 503 przy w pełni zdrowych podach. 503 sam w sobie mówi tylko „router żyje, backend nie" — bez przejścia łańcucha nie zgadniesz ogniwa.

---

## 25. Route nie działa — HostAlreadyClaimed

**Problem:** Hostname route'a jest już zajęty przez inny route (możliwe: w **innym namespace**). Router odrzuca nowy route.

**Objaw:**
```bash
oc get route app -o yaml
# status:
#   ingress:
#   - conditions:
#     - reason: HostAlreadyClaimed
#       status: "False"
#       type: Admitted
```
`oc get route` pokazuje route, ale ruch nie dochodzi / host nieprzydzielony.

**Ścieżka troubleshootingu:**
```bash
oc describe route app | grep -i -A2 reason
# kto zajął hosta? (wymaga uprawnień do -A):
oc get routes -A | grep app.apps.m1.local.net
```

**Naprawa:**
```bash
# (a) inny hostname:
oc delete route app
oc expose service app --hostname=app-v2.apps.m1.local.net
# (b) albo usuń konfliktujący route, jeśli to Twój stary artefakt
```

**Pułapka egzaminacyjna:** pole `spec.host` jest **immutable** — nie naprawisz przez `oc edit`; zawsze delete + create. Częsta przyczyna na egzaminie: własny stary route z poprzedniego zadania.

---

## 26. Route TLS — niedopasowana terminacja do backendu

**Problem:** Typ terminacji nie pasuje do tego, czym mówi backend.

Trzy warianty:
- **edge → backend mówi HTTPS**: router śle HTTP na port TLS → błędy/503 (powinno być reencrypt lub passthrough)
- **passthrough → backend mówi HTTP**: klient nie zestawi TLS (backend nie ma certyfikatu) → handshake error
- **reencrypt bez `destinationCACertificate`**, gdy cert backendu nie pochodzi z service-ca → router nie ufa backendowi → 503

**Ścieżka troubleshootingu:**
```bash
oc get route app -o yaml | grep -A6 tls:

# czym mówi backend? Pytaj z wnętrza:
oc rsh app-1 curl -sk https://localhost:8443/ && echo "backend mówi HTTPS"
oc rsh app-1 curl -s  http://localhost:8080/  && echo "backend mówi HTTP"

# co widzi klient z zewnątrz:
curl -kv https://app.apps.m1.local.net/
openssl s_client -connect app.apps.m1.local.net:443 -servername app.apps.m1.local.net
```

**Naprawa — dobierz terminację do backendu:**
```bash
# backend HTTP:
oc create route edge app --service=app --port=8080
# backend HTTPS, cert ma zostać end-to-end:
oc create route passthrough app --service=app --port=8443
# TLS na routerze + TLS do backendu:
oc create route reencrypt app --service=app --port=8443 \
  --dest-ca-cert=ca.crt        # zbędne, gdy cert backendu wystawiło service-ca
```

**Pułapka egzaminacyjna:** przy adnotacji `service.beta.openshift.io/serving-cert-secret-name` na Service certyfikat pochodzi z service-ca i **router ufa mu automatycznie** — reencrypt bez `--dest-ca-cert`. Przy własnym self-signed: `destinationCACertificate` obowiązkowe.

---

# SEKCJA H — RBAC, Quota, LimitRange (pody nie powstają)

---

## 27. FailedCreate — ServiceAccount nie istnieje

**Problem:** Deployment wskazuje `serviceAccountName`, którego nie ma w namespace.

**Objaw:** podów brak; `oc get rs` → CURRENT 0.

**Ścieżka troubleshootingu:**
```bash
oc describe rs <najnowszy-rs>
# Warning  FailedCreate  Error creating: pods "app-xxx" is forbidden:
# error looking up service account projekt-a/app-sa: serviceaccount "app-sa" not found

oc get sa
```

**Naprawa:**
```bash
oc create sa app-sa            # kontroler sam dokończy tworzenie podów
# albo wróć do domyślnego:
oc set serviceaccount deployment/app default
```

**Pułapka egzaminacyjna:** po `oc create sa` **nic więcej nie trzeba robić** — RS ponawia z backoffem. Cierpliwość albo `oc rollout restart` dla przyspieszenia.

---

## 28. FailedCreate — exceeded quota / „must specify limits"

**Problem:** ResourceQuota blokuje utworzenie poda — albo brakuje miejsca w quocie, albo pod **nie deklaruje** zasobów, których quota pilnuje.

**Objaw / Events na ReplicaSet (dwa warianty):**
```
Warning FailedCreate ... exceeded quota: compute-quota,
  requested: limits.memory=1Gi, used: limits.memory=3Gi, limited: limits.memory=4Gi

Warning FailedCreate ... failed quota: compute-quota:
  must specify limits.cpu for: app; limits.memory for: app
```

**Ścieżka troubleshootingu:**
```bash
oc describe rs <rs>
oc describe quota            # used vs hard — ile zostało?
oc describe limitrange       # czy są defaulty, które by wypełniły braki?
```

**Naprawa:**
```bash
# wariant "exceeded": zmieść się w quocie
oc set resources deployment/app --limits=memory=256Mi
oc scale deployment/app --replicas=2

# wariant "must specify": zadeklaruj zasoby...
oc set resources deployment/app --requests=cpu=100m,memory=128Mi \
  --limits=cpu=200m,memory=256Mi
# ...albo (rozwiązanie systemowe) utwórz LimitRange z default/defaultRequest —
# zadziała jak automatyczne wypełnianie formularza dla wszystkich podów w ns
```

**Pułapka egzaminacyjna:** współzależność **Quota ↔ LimitRange**: quota na compute czyni deklaracje zasobów obowiązkowymi; LimitRange z defaultami zdejmuje ten obowiązek z każdego deploymentu. „Must specify" przy istniejącym LimitRange = LimitRange nie ma `default`/`defaultRequest` dla tego zasobu.

---

## 29. Forbidden — pod łamie widełki LimitRange (min/max)

**Problem:** LimitRange wymusza min/max per kontener; pod deklaruje wartości poza widełkami.

**Objaw (Events na RS albo błąd przy `oc apply` gołego poda):**
```
pods "app-xxx" is forbidden:
  minimum memory usage per Container is 128Mi, but request is 64Mi
(albo: maximum cpu usage per Container is 1, but limit is 2)
```

**Ścieżka troubleshootingu:**
```bash
oc describe limitrange
# Type       Resource  Min    Max   Default Request  Default Limit
# Container  memory    128Mi  1Gi   256Mi            512Mi
oc get deployment app -o yaml | grep -A8 resources:
```

**Naprawa:**
```bash
# dostosuj deployment do widełek:
oc set resources deployment/app --requests=memory=128Mi --limits=memory=512Mi
# albo — jeśli zadanie na to pozwala — popraw LimitRange (oc edit limitrange ...)
```

**Pułapka egzaminacyjna:** LimitRange działa **tylko przy admission** — istniejące pody nie są sprawdzane wstecz. Objaw pojawia się dopiero przy tworzeniu nowych podów (rollout), co myli trop: „przecież wczoraj działało".

---

# SEKCJA I — Wolumeny w runtime

---

## 30. FailedMount / Permission denied na wolumenie (NFS, SELinux)

**Problem — dwa oblicza:**
- (a) montowanie w ogóle się nie udaje → pod wisi w `ContainerCreating`
- (b) montowanie działa, ale zapis na wolumen kończy się `Permission denied`

**Objaw (a):**
```bash
oc describe pod app-1
# Warning  FailedMount  Unable to attach or mount volumes: unmounted volumes=[data]
# Warning  FailedMount  MountVolume.SetUp failed for volume "pv-nfs":
#   mount failed: ... mount.nfs: Connection timed out
```

**Objaw (b):**
```bash
oc logs app-1
# touch: cannot touch '/mnt/data/test': Permission denied
```

**Ścieżka troubleshootingu:**
```bash
# (a) — warstwa infrastruktury:
oc get pv,pvc                                   # Bound? ścieżka/serwer w PV poprawne?
oc debug node/<node> -- chroot /host showmount -e <ip-serwera-nfs>   # eksport widoczny?

# (b) — warstwa uprawnień:
oc rsh app-1 id                                 # jakim UID/GID działa proces?
oc rsh app-1 ls -ld /mnt/data                   # właściciel/prawa na eksporcie
# na hoście (hostPath): kontekst SELinux
ls -lZ /data                                    # brak container_file_t = winowajca
```

**Naprawa:**
```bash
# (a): napraw serwer NFS / firewall / ścieżkę eksportu w definicji PV

# (b) NFS: uprawnienia na eksporcie (po stronie serwera):
chown -R 1000670000:0 /export/data   # albo chmod 770 + supplementalGroups w podzie

# (b) hostPath + SELinux — trwale:
semanage fcontext -a -t container_file_t '/data(/.*)?'
restorecon -Rv /data
```

**Pułapki egzaminacyjne:**
- `chcon` = zmiana **tymczasowa** (znika po relabelingu); `semanage fcontext` + `restorecon` = trwała. Na egzaminie zawsze wersja trwała.
- `FailedMount` przy Secret/CM montowanym jako **wolumen** (`secret "x" not found`) to ten sam status `ContainerCreating` — nie szukaj winy w NFS, sprawdź `oc get secret,cm`.

---

# SYNTEZA EGZAMINACYJNA — 12 odruchów, które rozwiązują te 30 problemów

1. **Zawsze ta sama sekwencja:** `oc get pods` → `oc describe pod` (Events + Last State) → `oc logs --previous` → `oc get events --sort-by=.lastTimestamp`.
2. **Podów nie ma wcale?** Problem jest na poziomie ReplicaSet: `oc describe rs` → FailedCreate = **quota / SCC / brak SA** (15, 27, 28, 29).
3. **`Pending`** = scheduler: zasoby, nodeSelector (też ukryty na namespace!), taint, PVC (1–5).
4. **Exit code'y na pamięć:** 0 = obraz nie-długodziałający, 1 = błąd aplikacji, 126/127 = command, 137 = OOMKilled **albo** kill po liveness (rozstrzyga `Reason` w describe).
5. **`CreateContainerConfigError`** = CM/Secret w **env**; `ContainerCreating` + FailedMount = CM/Secret/PV jako **wolumen**.
6. **refused vs timeout:** refused = brak endpointów / zły targetPort (17, 20, 21); timeout = NetworkPolicy DROP (22).
7. **Łańcuch HTTP:** Route → Service → Endpoints → Pod. 503 = przejdź łańcuch aż znajdziesz zerwane ogniwo (24).
8. **Permission denied w kontenerze?** Najpierw adnotacja `openshift.io/scc` na podzie; naprawa przez **SA + `add-scc-to-user`**, nigdy na użytkownika (15, 16).
9. **DNS:** krótka nazwa działa tylko we własnym namespace; FQDN `svc.ns.svc.cluster.local`; dowód: `nslookup` z `oc rsh` (23).
10. **Zestaw naprawczy imperatywny:** `oc set image | env | resources | probe | serviceaccount | selector` + `oc rollout restart` — pokrywa 80% napraw bez pisania YAML-a.
11. **Labele naprawiaj na `spec.template`**, hosta route'a przez delete+create (immutable), spec PVC przez delete+create (immutable).
12. **Pod-narzędzie do testów sieci:** `oc run tmp --rm -it --image=registry.access.redhat.com/ubi9/ubi -- curl -sv --max-time 5 <url>` — jednorazowy, sam się sprząta.
