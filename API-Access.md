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

## Create API

# Edit

## Edit Notebook

## Edit Dataset

## Edit API

