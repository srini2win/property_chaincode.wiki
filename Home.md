Please find below detail for each operation

#Register:
	1. Curl command :
		curl -X POST -d @register.json http://211.29.157.13:3000/chaincode --header "Content-Type:application/json"
	2. Register.json :
{
 "jsonrpc": "2.0",
 "method": "invoke",
 "params": {
     "type": 1,
     "chaincodeID":{
         "name":"mycc"
     },
     "ctorMsg": {
        "function":"register",
        "args": ["address_22345", "2/22345", "legalOwner_22345", "beneficialOwner_22345"]
     }
 },
 "id": 5
}

    3. Response : 
{
  "jsonrpc": "2.0",
  "result": {
    "status": "OK",
    "message": "b95d933b-3a70-4674-9100-3e587c9f03e6"
  },
  "id": 5
}

#Search all properties::
	1. Curl command :
		curl -X POST -d @search_all.json http:/ 211.29.157.13:3000/chaincode --header "Content-Type:application/json"
	2. search_all.json :
{
 "jsonrpc": "2.0",
 "method": "query",
 "params": {
     "type": 1,
     "chaincodeID":{
         "name":"mycc"
     },
     "ctorMsg": {
        "function":"search",
        "args":["ALL", ""]
     }
 },
 "id": 5
}

    3. Response : 
{
"jsonrpc": "2.0"
"result": {
"status": "OK"
"message": "{"properties":[{"folio_id":"1/12345","legalOwner":"legalOwner_12345","beneficialOwner":"beneficialOwner_12345","address":"address_12345","status":0},{"folio_id":"2/22345","legalOwner":"legalOwner_22345","beneficialOwner":"beneficialOwner_22345","address":"address_22345","status":0}]}"
}-
"id": 5
}

#Search with specific property:

    1. CURL command : curl -X POST -d @search.json http://211.29.157.13:3000/chaincode --header "Content-Type:application/json"
    2. search.json:
       {
 "jsonrpc": "2.0",
 "method": "query",
 "params": {
     "type": 1,
     "chaincodeID":{
         "name":"mycc"
     },
     "ctorMsg": {
        "function":"search",
        "args":["Folio_ID", "2/22345"]
     }
 },
 "id": 5
}
    2. SearchTypes:  “ALL" OR "Folio_ID" OR "Address" OR "LegalOwner" OR "BeneficialOwner"
    3. Response:
{
  "jsonrpc": "2.0",
  "result": {
    "status": "OK",
    "message": "{\"properties\":[{\"folio_id\":\"2/22345\",\"legalOwner\":\"legalOwner_22345\",\"beneficialOwner\":\"beneficialOwner_22345\",\"address\":\"address_22345\",\"status\":0}]}"
  },
  "id": 5
}



	
	