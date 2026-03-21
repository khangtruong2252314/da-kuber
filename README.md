USAGE:

* ``` export API_KEY=[your API KEY] ```
* ``` kubectl create secret generic api-key --from-literal=API_KEY=$API_KEY ```
* For all files: ```kubectl apply -f [name of file].yaml```
* Use ```kubectl get nodes -o wide``` to get node's IP
* Then access on port 30000

