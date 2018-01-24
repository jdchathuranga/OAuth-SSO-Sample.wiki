**Welcome to the OAuth-SSO-Sample wiki!**

This is an Simple iOS Application written in Swift.

The application has two targets, to demonstrate(and test) SSO. So you can run two targets as two different applications and test and see how SSO works.

The project is using Cocoapods for the dependency management, but i am including pods to this repository so anyone can run without need of having or installing pods themselves.
If anyone interested to install pods yourself, just run `pod install` from the project root.

The two targets are in the project named as People HR and Carpooling. There are two ViewControllers associated with each target.

`AuthViewController.swift` - Carpooling target.

`AuthViewController2.swift` - People HR target.

Both of above files are identical except the client configurations used for Open Auth.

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


# Setting up the OAuth Application.

Login to the WSO2 Identity Server 5.4.0 with Admin account, Now you need to add new Service Provider and configure OAuth, for that follow these steps.
1. Add New Service Provider. (**Main > Service Providers > + Button**).
2. Under added Service Provider, Expand **Inbound Authentication Configuration** and then go to **OAuth/OpenID Connect Configuration** and Click **Configure**
3. Enter your callback URL. This has to be unique for your application. It is better to follow reverse domain notation for this callback url.
4. Tick **PKCE Mandatory**, based on your preferences.

Once you add these settings you will be able to see the OAuth Client Key(Which is your client_id) and OAuth Client Secret(which is your client_secret).

If you need to try SSO, you need to do this twice for two applications, so you can get two set of configurations.

To configure iOS Application with OAuth, you need followings.

* client_id - Already configured above.
* client_secret - Already configured above.
* redirect_uri - This is the callback url you have given in the step 3.

Then you need authorize url and token url, which are formed in following pattern.
Authorize URI - https://<your Identity server base url>/oauth2/authorize
Token URI - https://<your Identity server base url>/oauth2/token

For the demo application, my urls would be 
`https://www.wso2oauth.com:9443/oauth2/authorize`
`https://www.wso2oauth.com:9443/oauth2/token`

Now you can add these configurations to the iOS application targets. since you have two set of configurations, you can configure `AuthViewController.swift` and `AuthViewController2.swift`.

Now you can open your Xcode project(`IAM-OAuth.xcworkspace`) and Run.

# How to Test SSO

Run one Target and Tap the login link, It will pops up the login prompt (in a SFSafariViewController), enter your user name and password, and login. Then you need to approve access for the Application. (you can add new user accounts by Going to **Main > Users and Roles**)

Run Other Target, and Tap the login link, it won't ask login prompt, since you are already logged in to the other application, you only need to approve access for the application.


**NOTE : iOS does not sharing session if you are not using persistent session, so you must tick **Remember Me** option when you are login.**
**If you kill the iOS application using Xcode's Stop button, SSO won't work. This is probably due to, if Xcode kills the application, the application will not be able to share the Session.**

