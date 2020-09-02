Follow this guide to set up your MySQL environment on GCP. 

1. From the nav menu, click on **APIs & Services** and select Library. 
2. Type **Compute Engine API** in the search bar and click the Enable button to enable the API. 
3. From the nav menu, go to **IAM** and find your default Compute Engine service account. Click on the pencil icon next to it and add the Storage Admin role. Save the changes.  
4. From the nav menu, click on **SQL** and then click on Create Instance. 
5. From the create an instance screen, click on **Choose MySQL**. 
6. Name your Cloud SQL instance. For example, cs327e-mysql. 
7. Set a root password. Make sure you remember it!
8. For region, choose us-central1 (Iowa) and Zone, Any. 
9. For database version, accept the default, MySQL 5.7. 
10. Click on configuration options
11. Expand the Connectivity option and **uncheck Public IP** and **check Private IP**. 
12. Expand the Backups, recovery and high availability option and uncheck Enable point-in-time recovery. 
13. Don't make any other changes. 
14. Click the Create button to create your MySQL instance. 
15. While your instance is being created, go to the Jupyter Setup guide to set up your Jupyter notebook environment. 
16. Once your Jupyter environment is running, go to Jupyter Lab. 
17. Open a terminal window and run `sudo apt-get install mysql-client`
18. In your home directory, create a `.my.cnf` file with the following content:

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. 

19. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
20. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your instance, your environment is set up properly. 