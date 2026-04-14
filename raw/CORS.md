Cross origin Resource Sharing

[[Flask]]
```python
csp = {
    'default-src': '\'self\''
}
# talisman = Talisman(app, content_security_policy=csp)

# Enable Cross Origin Resource Sourcing (CORS) policies
CORS(app, resources={"/*": {"origins": "https://kevinplaythi-3000.theianext-1-labs-prod-misc-tools-us-east-0.proxy.cognitiveclass.ai"}})
```

allow just the right url with CORS