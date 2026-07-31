

## <mark style="background: #FFB8EBA6;"> 1. Screenshot of Okta AD Agent showing Connected status</mark>


### Steps to create AD on VM (windows server 2022):

1. configure the static  network though bridge or NAT 
2. Install the Active directory domain services .
3. Add new forest with domain @lab.local
4. Reboot and verify if the AD is working
5. Create basic AD structure like OU, users.
6. Install Okta AD Agent on DC01
7. Connect Agent to your Okta tenant
8. Configure User Import
9. Run Import      
10. Users appear in Okta



![Making AD Agent](Attachments/Making%20AD%20agent.png)




## <mark style="background: #FFB8EBA6;">2.  Screenshot of an imported AD user showing AD-sourced attributes</mark>

### Steps Performed

1. Create a User in Active Directory On **DC01**:
2. Synchronize AD with Okta
3. Verify Imported User
4. . Confirm AD-Sourced Attributes





![Imported AD](Attachments/Imported%20AD.png)


## <mark style="background: #FFB8EBA6;">3. Screenshot of successful delegated authentication test</mark>


## Steps Performed

### 1. Enable Delegated Authentication

In Okta:   *Directory→ Directory Integrations → Active Directory*

Enable Delegated Authentication

![Delegated](Attachments/delegated.png)


##  <mark style="background: #FFB8EBA6;">4.Architecture diagram: DC01 -> Okta AD Agent -> Okta Cloud </mark>


![Lab 2 Architecture](Lab2excalidraw.svg)
