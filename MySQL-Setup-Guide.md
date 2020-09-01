Follow this guide to set up your MySQL environment on GCP. 

1. From the nav menu, click on **APIs & Services** and select Library. 
2. Type **Compute Engine API** in the search bar and click the Enable button to enable the API. 
3. From the nav menu, click on **SQL** and then click on Create Instance. 
4. From the create an instance screen, click on **Choose MySQL**. 
5. Name your Cloud SQL instance. For example, cs327e-mysql. 
6. Set a root password. Make sure you remember it!
7. For region, choose us-central1 (Iowa) and Zone, Any. 
8. For database version, accept the default, MySQL 5.7. 
9. Click on configuration options
10. Expand the Connectivity option and **uncheck Public IP** and **check Private IP**. 
11. Expand the Backups, recovery and high availability option and uncheck Enable point-in-time recovery. 
12. Don't make any other changes. 
13. Click the Create button to create your MySQL instance. 
14. While your instance is being created, go to the Jupyter Setup guide to set up your Jupyter notebook environment. 
15. Once your Jupyter environment is running, go to Jupyter Lab. 
16. Open a terminal window and run `sudo apt-get install mysql-client`
17. In your home directory, create a `.my.cnf` file with the following content:

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. 

18. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
19. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your instance, your environment is set up properly. 