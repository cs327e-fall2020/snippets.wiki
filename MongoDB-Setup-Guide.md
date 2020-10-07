Follow this guide to set up your MongoDB environment on GCP. 

Install MongoDB Community Edition:
1. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
1. `sudo apt-get install gnupg`
1. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
1. `echo "deb http://repo.mongodb.org/apt/debian stretch/mongodb-org/4.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`
1. `sudo apt-get update`
1. `sudo apt-get install -y mongodb-org`

Start up MongoDB (mongod service):
1. `sudo systemctl start mongod`
1. `sudo systemctl status mongod`
1. `sudo systemctl enable mongod`

Start using Mongo via the `mongo` shell:
1. `mongo`

Expected output:<br>
`$ mongo`<br>
`MongoDB shell version v4.4.1`<br>
`connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb`<br>
`Implicit session: session { "id" : UUID("6182d945-ee03-4da3-b329-e257b404a23a") }`<br>
`MongoDB server version: 4.4.1`<br>
`Welcome to the MongoDB shell.`<br>
`For interactive help, type "help".`<br>

**If you see any errors (instead of this output), stop and debug.** <br>

2. `db`<br>
3. `use mydb`<br>
4. `db.mycoll.insertOne( { x: 1 } )`<br>
5. `show collections`<br>
6. `db.mycoll.find()`<br>