# Vagrant Getting Started Lab

## 1. Vagrant Installation and Verification

### Introduction

Vagrant is a tool used to automate the creation and management of virtual machines. It helps developers create consistent development environments.

### Installation

Vagrant was previously downloaded and successfully installed on my Windows computer.

### Verification

I opened the VS Code PowerShell terminal and executed the following command:

```powershell
vagrant --version
```

The command displayed the installed Vagrant version, confirming that Vagrant was successfully installed and working.

### Screenshot Evidence

![alt text](01-vagrant-installation.png)

## 2. Verifying the Installation

### screenshot 
![alt text](<$ vagrant .png>)

### purpose

The purpose of running the vagrant command on the commad prompt is to show the how common commands associated with vagrant.



## 3. Create a Directory 

### Objective 

The purpose of creating a directory is to ensure all works and neatly documented and saved it the appropraite path


- **mkdi** command is used to create a new directory 

- ^^ cd means changes in directories.


![alt text](<mkdir vagrant_getting_started.png>)


## 4. Initialising the vagrant project 

![alt text](<$ vagrant init.png>)

* A vagrantfile was created after attempting the $ vagrant init 


![alt text](<vagrantfile created .png>)



## 5. Configuring the Vagrantfile 

![alt text](<configuring the vagrantfile.png>)


## 6. Starting the Virtual Machine


**using $ vagrant up**

![alt text](<using vagrant up .png>)


### 6.1 Accessing Virtual Machine:

- Using the $ vagrant ssh, the result is shown in the screen shot below 


![alt text](<accessing vagrant ssh .png>)

Also to return to the pwershell, i typed exit 


## 7. Stopping and Destroying the Virtual Machine

The comamnd to use here will be $ vagrant halt and $ vagrant destroy

**using vagrant halt**

![alt text](<vagrant halt .png>)

**using $ vagrnat destroy**

![alt text](<vagrant destroy .png>)

