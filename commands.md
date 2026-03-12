- to access one ec2 server
   ssh -i "my_linux.pem" ubuntu@13.61.149.57

- to access second ec2 server
   ssh -i "my_ubuntu.pem" ubuntu@13.60.24.219
 

- sudo apt update 

- sudo apt install php apache2 mysql-client php-mysqli unzip -y

- sudo rm /var/www/html/index.html

- sudo cp -r car-rental-project/* /var/www/html

- sudo mysql -h rds_endpoint -u admin -p carrental < carrental.sql

- to access remote rds mysql
 mysql -h rds_endpoint -u admin -p


- create database carrental;

- create user 'myuser'@'%' identified by 'myuser123';

- grant all privileges on carrental.* to 'myuser'@'%';

- flush privileges;

- use carrental;

- select * from tblusers;
