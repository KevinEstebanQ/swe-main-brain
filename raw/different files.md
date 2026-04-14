[[python]]
## Always try to use pandas
```python
import pandas as pd
```

## CSV
```python
pd.read_csv(filename)
```

## Json
```python
import json
with open(filename, 'r') as f:
	json_object = json.load(f)
	
json.dump(dict, file*) <-write to json_file from dict

json.dumps(dict, indent="#") <--create json obj from dict 

json.load(file*)  <--loads as python dict
```

### XML
```python
 import xml.etree.ElementTree as etree
 ----
 or use pd.read_xml(, xpath="/employes/details")
 ----
 
 tree= etree.parse(filename)
 root=tree.getroot()
 
 #if no columns
 headers = ["name", "Phone #", "Bd"]
 df = pd.DataFrame(columns = headers)
 
 for node in root:
	 name = node.find('Name').text
	 phone = node.find('Number').text
	 df.df.append(pd.Series([name, phone,...], index=headers, ognore_index=True))
	 
```

# If No Headers
```python
df.columns = ["h1", "hn",.....]
```