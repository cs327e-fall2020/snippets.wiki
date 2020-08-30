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
