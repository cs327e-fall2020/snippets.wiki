Follow this guide to set up your MySQL environment on GCP. 

1. From the nav menu, click on **APIs & Services** and select Library. 
1. Type **Compute Engine API** in the search bar and click the Enable button to enable the API. 
1. Type **Cloud SQL Admin API** in the search bar and click the Enable button to enable the API.
1. From the nav menu, go to **IAM** and find your default Compute Engine service account. Click on the pencil icon next to it and add the Storage Admin role. Save the changes.  
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose MySQL**. 
1. Name your Cloud SQL instance. For example, cs327e-mysql. 
1. Set a root password. Make sure you remember it!
1. For region, choose us-central1 (Iowa) and Zone, Any. 
1. For database version, accept the default, MySQL 5.7. 
1. Click on configuration options
1. Expand the Connectivity option and **uncheck Public IP** and **check Private IP**. 
1. Expand the Backups, recovery and high availability option and uncheck Enable point-in-time recovery. 
1. Don't make any other changes. 
1. Click the Create button to create your MySQL instance. 
1. While your instance is being created, go to the Jupyter Setup guide to set up your Jupyter notebook environment. 
1. Once your Jupyter environment is running, go to Jupyter Lab. 
1. Open a terminal window and run `sudo apt-get install mysql-client`
1. In your home directory, create a `.my.cnf` file with the following content:

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. 

1. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
1. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your instance, your environment is set up properly. 