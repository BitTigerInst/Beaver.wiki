Cloud = virtualization + data centre 

# Virtualization Application
Vagrant (VM manager): is commonly used to deploy environment in Windows
Docker (container): based on Linux system, faster than VM


# Solutions for Windows
目前比较流行在Docker上部署开发环境，但是由于Docker的Windows安装包也是需要先安装虚拟机， 再基于PowerShell操作，个人感觉操作体验并不如原生Linux环境顺手。以下提供一个可行的解决方案

## Vagrant + Docker
Vagrant可以提供虚拟机的管理。

在Vagrant搭建的虚拟机中安装Docker。开发环境在Docker中搭建，搭建完成后可以打包上传镜像，便于其他人部署。


# Application of Virtualization

## AWS EC2 AutoScaling
AWS的EC2提供AutoScaling机制，能根据访问流量自动scale up/down
###基本步骤
1. 创建IAM用户，security group
2. 创建基本instance，在instance中构建开发环境，并设置好开机需要启动的service
3. 将instance中部署好的环境，打包成镜像AMI
4. 创建load balancer, 指定security group, health check
5. 创建Auto scaling group, 基础镜像选择打包好的AMI,并指定security group，auto scaling policy， 将其分配给load balancer
6. 如无域名，可以直接使用load balancer提供的五级域名进行外部访问

以上为创建Auto Scaling的基本流程，当然其中还有很多大坑



# Reference