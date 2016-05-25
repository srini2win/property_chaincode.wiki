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
	
	