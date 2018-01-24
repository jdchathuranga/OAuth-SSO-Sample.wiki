Welcome to the OAuth-SSO-Sample wiki!

This is an Simple iOS Application written in Swift.

The application has two targets, to demonstrate(and test) SSO. So you can run two targets as two different applications and test and see how SSO works.

The project is using Cocoapods for the dependency management, but i am including pods to this repository so anyone can run without need of having or installing pods themselves.
If anyone interested to install pods yourself, just run `pod install` from the project root.

The two targets are in the project named as People HR and Carpooling. There are two ViewControllers associated with each target.

AuthViewController.swift - Carpooling target
AuthViewController2.swift - People HR target
Both of above files are identical except the client information used for Open Auth.

# Configuring the Server

First you need to run WSO2 Identity Server 5.4.0 in your computer(or server).
This guide assumes that you will be running WSO2 Identity server on your local computer.
If you are running the server locally it is advised to map a hostname by editing your host file (/etc/hosts in macOS)

I have added following line to the host file, so i can access the server using www.wso2oauth.com url.

`127.0.0.1       www.wso2oauth.com`

By Default WSO2 Identity server uses HTTPS so you need to generate self signed certificate for your domain and added to the WSO2 identity server.

You can follow [This](https://www.yenlo.com/blog/setting-up-wso2-with-a-valid-certificate) tutorial to get an idea how to add new certificate for the WSO2 Server.

# Configuring the iOS Simulator.

If you are using self signed certificate, you have to add your certificate to simulator and mark it as trusted certificate. By default there is no way to do this.
To do this, you need to export the certificate as `.cer` file.
Then you can use [This](https://github.com/yageek/iostrust) tool to install the certificate on the simulator.
Once you have install the tool on your mac you can run `iostrust certname.cer` to install the certificate on the simulator, the tool will do the rest.
Then you need to go to,
**Settings App > About > Certificate Trust Settings** and Enable full trust for your root certificate.
(I found this annoying behaviour with the simulator, when you made the above change, it disabled automatically you need to do this couple of times and it will keep enabled. and once you make this change you need Quit the simulator and Re-Open)
