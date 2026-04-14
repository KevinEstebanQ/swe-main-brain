[[Monitoring and Observability]]

--env="INSTANA_AGENT_ENDPOINT=ingress-pumpkin-saas.instana.io" \


   --env="INSTANA_AGENT_ENDPOINT_PORT=443" \

   --env="INSTANA_AGENT_KEY=vvroWIIVR9W1fvw87f9P1Q" \

   --env="INSTANA_DOWNLOAD_KEY=vvroWIIVR9W1fvw87f9P1Q" \

   icr.io/instana/agent
ineum('reportingUrl', 'https://pumpkin.instana.io/eum/');

  ineum('key', 'LUxMBDVmRGaYb7TnABAPYg');




sudo docker run \
   --detach \
   --name instana-agent \
   --volume /var/run:/var/run \
   --volume /run:/run \
   --volume /dev:/dev:ro \
   --volume /sys:/sys:ro \
   --volume /var/log:/var/log:ro \
   --privileged \
   --net=host \
   --pid=host \
   --env="INSTANA_AGENT_ENDPOINT=ingress-pumpkin-saas.instana.io" \
   --env="INSTANA_AGENT_ENDPOINT_PORT=443" \
   --env="INSTANA_AGENT_KEY=vvroWIIVR9W1fvw87f9P1Q" \
   --env="INSTANA_DOWNLOAD_KEY=vvroWIIVR9W1fvw87f9P1Q" \
   icr.io/instana/agent
<script>
  (function(s,t,a,n){s[t]||(s[t]=a,n=s[a]=function(){n.q.push(arguments)},
  n.q=[],n.v=2,n.l=1*new Date)})(window,"InstanaEumObject","ineum");

  ineum('reportingUrl', 'https://pumpkin.instana.io/eum/');
  ineum('key', 'hS4caT6MQHSL85BWB4i9pQ');
  ineum('trackSessions');
</script>
<script defer crossorigin="anonymous" src="https://eum.instana.io/1.8.1/eum.min.js" 
 integrity="sha384-qFzHZ5BC7HOPEBSYkbYSv+DBWrG34P1QW9mIaCR41db6yOJNYmH4antW6KLkc6v1"></script>