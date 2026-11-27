oc create namespace openshift-lightspeed --dry-run=client -o yaml | oc apply -f -

read -s OPENAI_API_KEY    # wklej klucz, nie trafi do historii powłoki
oc create secret generic openai-api-key -n openshift-lightspeed \
  --from-literal=apitoken="$OPENAI_API_KEY"
unset OPENAI_API_KEY
