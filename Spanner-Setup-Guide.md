Follow this guide to set up your environment for Spanner. 

### Install and Configure the Spanner Emulator:
1. `sudo apt-get install google-cloud-sdk-spanner-emulator`
1. `gcloud beta emulators spanner start &`

Once you see `Cloud Spanner emulator running, REST server listening at localhost:9020, gRPC server listening at localhost:9010`, press Enter to return to the shell prompt. 

3. `gcloud config configurations create emulator`

Expected output:<br>
`Created [emulator].`<br>
`Activated [emulator].`<br>

4. `gcloud config set auth/disable_credentials true`
5. `gcloud config set project spanner-project` 

Expected output:<br>
`Updated property [core/project].`<br>
`WARNING: You do not appear to have access to project [spanner-project] or it does not exist.`<br>

6. `gcloud config set api_endpoint_overrides/spanner http://localhost:9020/`
7. `gcloud spanner instance-configs list`

Expected output: <br>
`NAME             DISPLAY_NAME`<br>
`emulator-config  Emulator Instance Config`

### Create Spanner instance and database:
1. `gcloud spanner instances create span-instance --config=emulator-config --description="Spanner Test Instance" --nodes=1`

Expected output: <br>
`Creating instance...done.`

2. `gcloud spanner databases create span-database --instance span-instance --ddl "CREATE TABLE T1 (Key INT64, Value STRING(MAX)) PRIMARY KEY (Key)"`

Expected output: <br>
`Creating database...done.`

### Install Go (needed to run Spanner-cli):
1. `curl -O https://storage.googleapis.com/golang/go1.15.2.linux-amd64.tar.gz`
1. `tar -xvf go1.15.2.linux-amd64.tar.gz`
1. `sudo chown -R root:root ./go`
1. `sudo mv go /usr/local`

Add variables to your .bash_profile:<br>
`export GOPATH=$HOME/go`<br>
`export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin`<br>
`export SPANNER_EMULATOR_HOST="localhost:9010"`<br>

5. `source .bash_profile`
6. `go help`


### Install and configure Spanner cli:
1. `go get -u github.com/cloudspannerecosystem/spanner-cli`

Be patient. This command may take a couple minutes to run. <br>

2. create a file named `.spanner_cli.cnf` with the following lines:

`[spanner]`<br>
`project = span-project`<br>
`instance = span-instance`<br>
`database = span-database`<br>

3. `spanner-cli`

Expected output: <br>
`Connected.` <br>


### Troubleshooting

If you run into problems connecting to your database with the cli, use the [gcloud spanner commands](https://cloud.google.com/sdk/gcloud/reference/beta/spanner) instead. 


