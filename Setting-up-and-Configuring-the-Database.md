# Preface
To use a different database, the entire server code would need to be rewritten. Due to time constraints, a generic interface was not created for Mongo, since it requires the use of Promises, while many other DB technologies do not. It would be possible to use Amazon DynamoDB easily, since it is compatible with Mongo. However, the mobile apps and website all rely on the JSON responses from a NoSQL database. If a relational database were to be used, the responses would be to be turned into JSON before sending to the respective clients.

Below is a helpful reference to familiarize yourself with MongoDB and NoSQL databases if you wish to use or extent this project.

https://docs.atlas.mongodb.com/getting-started/

# Setting Up New Instance of MongoDB and Configuring For Use in the Project
1.  Create an atlas cluster (recommended to choose free options)

    a. Follow steps defined at https://docs.atlas.mongodb.com/tutorial/create-atlas-account/

    b. Make note of the password chosen/provided, so that it can be added to the connection string later

2. Deploy the cluster

    a. Follow steps defined at https://docs.atlas.mongodb.com/tutorial/deploy-free-tier-cluster/

3. Add dev IP addresses to allowed list (or 0.0.0.0 if allowing all traffic is acceptable for your application)

    a. See for detailed steps https://docs.atlas.mongodb.com/security/add-ip-address-to-list

4. Get connection string by clicking the Connect button for your cluster

    ![mongo_config_0](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mongo_config_0.png?raw=true)

5. Choose "Connect your application"

    ![mongo_config_1](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mongo_config_1.png?raw=true)

6. Select the node configuration as shown below

    ![mongo_config_2](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mongo_config_2.png?raw=true)

7. Update the env.js file within the project with the password from the earlier step, the connection string, and the database name. The authors of this project have the database name defaulted to cs530, but you are free to update the name to another value more appropriate to your project.

    ![mongo_config_3](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mongo_config_3.png?raw=true)

# Addition of Categories
To add or remove category tags that use can subscribe to, this can simply be done by adding or removing items from the "Categories" collection with MongoDB.