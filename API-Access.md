# Create

## Create Notebook

The ones that do not have any known value can be left out of the query being sent to the server.

**Request sent**:
```
var notebook_details = {
  'sol_name': '${name}',
  'description': '${notebook_desc}',
  'price': '${price}',
  'language': '${lang}',
  'ensemble': '${ensemble}',
  'metaensemble': '${metaensemble}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

var user_cred = {
  'username': '${uname}',
  'password': '${passw}'	
};

mutation createNotebook(cred: user_cred, details: notebook_details) {
  created_at,
  price,
  DIN,
}
```

**Response received** :
```
{
  "created_at": ${value},
  "price": ${price}
} 
```

## Create Dataset

**Request sent**:
```
var dataset_details = {
  'sol_name': '${name}',
  'category': '${category}',
  'parent': '${parent}',
  'type': '${type}',
  'file': '${file}',
  'description': '${dataset_desc}',
  'price': '${price}',
  'language': '${lang}',
  'ensemble': '${ensemble}',
  'metaensemble': '${metaensemble}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

var user_cred = {
  'username': '${uname}',
  'password': '${passw}'	
};

mutation createDataset(cred: user_cred, details: dataset_details) {
  created_at,
  price,
  DIN,
}
```

**Response received** :
```
{
  "created_at": ${value},
  "price": ${price}
} 
```

## Create API

**Request sent**:
```
var api_details = {
  'sol_name': '${name}',
  'description': '${api_desc}',
  'price': '${price}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

var user_cred = {
  'username': '${uname}',
  'password': '${passw}'	
};

mutation createAPI(cred: user_cred, details: api_details) {
  created_at,
  price,
  DIN,
}
```

**Response received** :
```
{
  "created_at": ${value},
  "price": ${price}
} 
```

# Edit

## Edit Notebook

**Request sent**:
```
var details_to_edit = {
  'sol_name': '${name}',
  'description': '${notebook_desc}',
  'price': '${price}',
  'language': '${lang}',
  'ensemble': '${ensemble}',
  'metaensemble': '${metaensemble}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

mutation editNotebook(cred: user_cred, DIN: '${DIN}', edit: details_to_edit) {
  DIN,
  price,
}
```

## Edit Dataset

**Request sent**:
```
var details_to_edit = {
  'sol_name': '${name}',
  'category': '${category}',
  'parent': '${parent}',
  'type': '${type}',
  'file': '${file}',
  'description': '${dataset_desc}',
  'price': '${price}',
  'language': '${lang}',
  'ensemble': '${ensemble}',
  'metaensemble': '${metaensemble}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

mutation editDataset(cred: user_cred, DIN: '${DIN}', edit: details_to_edit) {
  DIN,
  price,
}
```

## Edit API

**Request sent**:
```
var details_to_edit = {
  'sol_name': '${name}',
  'description': '${api_desc}',
  'price': '${price}',
  'status': '${status}',
  'model_graph_id': '${id}'
};

mutation editAPI(cred: user_cred, DIN: '${DIN}', edit: details_to_edit) {
  DIN,
  price,
}
```

# Delete

## Delete Notebook

**Request sent**:
```
mutation deleteNotebook(cred: user_cred, DIN: '${DIN}') {
}
```

## Delete Dataset

**Request sent**:
```
mutation deleteDataset(cred: user_cred, DIN: '${DIN}') {
}
```

## Delete API

**Request sent**:
```
mutation deleteAPI(cred: user_cred, DIN: '${DIN}') {
}
```

# Buy

## Buy Notebook

**Request sent**:
```
mutation buyNotebook(cred: user_cred, DIN: '${DIN}') {
  sol_name
  category
  parent
  type
  file
  description
  price
  language
  ensemble
  metaensemble
  status
  model_graph_id
}
```

## Buy Dataset

**Request sent**:
```
mutation buyDataset(cred: user_cred, DIN: '${DIN}') {
  description
  language
  ensemble
  metaensemble
  model_graph_id
}
```

## Buy API

**Request sent**:
```
mutation buyAPI(cred: user_cred, DIN: '${DIN}') {
  description
}
```