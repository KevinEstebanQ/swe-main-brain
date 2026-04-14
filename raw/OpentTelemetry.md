[[Monitoring and Observability]]

1. install open telemetry
```
pip install opentelemetry-instrumentation-flask flask

```

2. example open telemetry setup
```python

from opentelemetry import trace 
from flask import Flask,request 
from opentelemetry.sdk.resources import Resource 
from opentelemetry.sdk.trace import TracerProvider 
from opentelemetry.sdk.trace.export import BatchSpanProcessor 
from random import randint 
from opentelemetry.sdk.trace.export import ConsoleSpanExporter 
app = Flask(__name__) 
provider = TracerProvider() 
processor = BatchSpanProcessor(ConsoleSpanExporter()) 
provider.add_span_processor(processor) 
trace.set_tracer_provider(provider) 
tracer = trace.get_tracer(__name__) 

@app.route("/roll") 
def roll(): 
  with tracer.start_as_current_span( 
    "server_request",  
    attributes={ "endpoint": "/roll" }  
  ): 

    sides = int(request.args.get('sides')) 
    rolls = int(request.args.get('rolls')) 
    return roll_sum(sides,rolls) 

def roll_sum(sides, rolls): 
  span = trace.get_current_span() 
  sum = 0 
  for r in range(0,rolls): 
    result = randint(1,sides) 
    span.add_event( "log", { 
      "roll.sides": sides, 
      "roll.result": result, 
    }) 
    sum += result 
  return  str(sum) 


```
4. Three concepts are seen here: provider, processor, and tracer.

- A provider: The API entry point that holds configuration. In this case, it is a TracingProvider.
    
- A processor: The method of sending the created elements or spans onward.
    
- A tracer: An actual object that creates the spans.
make sure opentelemetry-distro is installed
```
pip install opentelemetry-distro \ opentelemetry-exporter-otlp opentelemetry-bootstrap -a install
```
* opentelemetry-instrument command with the appropriate parameters to enable auto-instrumentation. In this example, you will use Flask run as the method to run the script:
```
opentelemetry-instrument --traces_exporter console flask run

```