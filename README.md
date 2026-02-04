1. Sign up and register at redhat website.
2. Go to **Red hat hybrid console** and download the Windows local installer.
3. https://console.redhat.com/
4. https://developers.redhat.com/products/openshift-local
5. Select Download/Install for Laptop, then fill out a form and select Windows from your console.

Step-by-Step Guide

1. **Log in**: Ensure you are signed in to your Red Hat account on the Red Hat Hybrid Cloud Console.
2. **Navigate to the OpenShift Local Page**: Go directly to the OpenShift Local download page.
3. **Select Platform**: On the page, select **Windows** as your target platform.
4. **Download Installer**: Click the **Download OpenShift Local** button. This will download a `crc-windows-installer.zip` file.
5. **Download Pull Secret**: In the section below the installer download, click the **Download pull secret** button. This saves a JSON file containing the necessary credentials for setting up your local cluster.
6. **Extract the Installer**: Unzip the downloaded file (`crc-windows-installer.zip`) to find the `crc-windows-amd64.msi` installer file.
7. **Run the Installer**: Execute the `.msi` file and follow the installation prompts. The installer may require Administrator privileges.

Step-by-Step-Guide (Incase you want to install Openshift in another Drive like D)

1. **Errors:**
	a. **Antivirus:** Your defender/antivirus may be blocking. *Solution is that you manually check and allow processes to be trusted.*
	b. **Environment Variable:** Setting the **environment variable** adding a new path to your D drive location.
	c. **Create a Symbolic Link:** So openshift continues to run installing files in the predefined link, but actually converting the link to a symbolic link to redirect its destination is the best solution to ***Installing Redhat Openshift locally on Windows.***


#### Running OpenShift on your local machine

1. Starting OpenShift the first time

```
crc start --pull-secret-file <path_to_your_pull_secret.txt>

- This can take between 20 - 30 minutes depending on your system resources.
```

2. Creating a new project

```
oc new-project nginx-test
```

3. Switching to the newly created project

```
oc get projects --> to list all the projects

oc project nginx-test
```

4. Running and creating k8s resources/deployments and service

```
oc create -f app-nginx.yaml
```

5. Creating Routes and Exposing

```
oc get services

oc expose service nginx-service

oc get route nginx-service
```

6. Delete All resources

```
oc delete -f nginx-app.yaml
```

7. Stop Openshift

```
crc stop
```