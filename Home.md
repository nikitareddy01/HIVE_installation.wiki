Welcome to the HIVE_installation wiki!
## prerequsites:

1.7zip-in order to extract tar.gz <br />
2.Installing Hadoop- you must have a Hadoop Cluster installed and running<br />
3.Apache Derby-Apache Hive requires a relational database to create its Metastore<br />

**step 1: Downloading Apache Hive binaries**<br />
**step 2:Open command prompt, go to the folder where you have download Hive and run the following command:**<br />
$ tar -xvf apache-hive-3.1.1-bin.tar.gz<br />

**step 3:setting environment variables**<br />
Add Hive path to the environment variable. Open the environment variable window by searching it in the start menu. Next, refer to the following pictures to add path:<br />
![img_1](https://user-images.githubusercontent.com/43108647/102071092-0516ed00-3e26-11eb-87cb-6a521f3c245a.PNG)
![img_2](https://user-images.githubusercontent.com/43108647/102071338-57f0a480-3e26-11eb-97ca-803549c9671b.PNG)
![img_3](https://user-images.githubusercontent.com/43108647/102071387-6939b100-3e26-11eb-9619-2c04d0004a91.PNG)
![img_4](https://user-images.githubusercontent.com/43108647/102071415-735baf80-3e26-11eb-97ef-ccc548344d3d.PNG)

**step 4:Configuring Hive**<br />
Go to the hive folder and open the conf folder in it. Now copy the file hive-default.xml.template and paste it and rename the new file to hive-site.xml<br />

Open the hive-site.xml file and find the property<br />
![img_5](https://user-images.githubusercontent.com/43108647/102071579-aef67980-3e26-11eb-90c5-e1d05a529d64.PNG)<br />
Replace <IP address of your host> to your IP address..<br />
![img_6](https://user-images.githubusercontent.com/43108647/102071593-b6b61e00-3e26-11eb-8366-08bc1fee3e8e.PNG)

Done. Hive is installed. To verify the installation, open the command prompt and run the following:<br />

$ hive –help