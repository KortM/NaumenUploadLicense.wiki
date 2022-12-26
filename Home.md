Used for automatic certificate delivery to Naumen
### Build
go build main.go

### Run
./main 

### Configure
After the first launch, a configuration file config.cfg will be created, where you need to specify the values:
* sender - sender's mailbox
* passwd - password
* server - SMTP server
* port - SMTP server port
* recepient - recepient email address
* keystore - password for keystore tools keytool

### Examples
![image](https://user-images.githubusercontent.com/36210584/209541069-8dd401b5-314b-4217-9393-98e656ebe92a.png)
