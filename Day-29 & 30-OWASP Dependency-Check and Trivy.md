#### Name: Ch Sai Viharika
#### Student ID: STU-00058
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# GIR-internship-month1

## Day 29 & 30 – OWASP Dependency-Check and Trivy — Vulnerability Scanning

# Practical Implementation

# Step1:

- In this step we went to a website "ndv.nist.gov" and given the details and submitted
- After that it will generate the token and then copy the token and keep in ur notepad for further use
  
<img width="1920" height="1080" alt="Screenshot (248)" src="https://github.com/user-attachments/assets/8f032560-d4ce-4ed3-a2b6-0d9cb73846f7" />

<img width="1920" height="1080" alt="Screenshot (249)" src="https://github.com/user-attachments/assets/d1157c9a-7fb5-472d-9fd7-f3196e57602c" />

<img width="1920" height="1080" alt="Screenshot (250)" src="https://github.com/user-attachments/assets/3e7764ea-a458-4d54-90b6-72986ef80bb2" />


# Step2:

- I connected to my AWS EC2 Ubuntu instance using the `ssh` command with my `.pem` key file.
- I created a directory named `/opt/dc-data` using the `sudo mkdir -p` command to store Dependency-Check data.
- I changed the directory ownership using `sudo chown ubuntu:jenkins /opt/dc-data`.
- I used `sudo chmod 2775 /opt/dc-data` to set the required directory permissions.
- I entered my NVD API key using the `read -s` command and exported it using `export NVD_API_KEY`.
- I navigated to the `workshop_app` directory using the `cd workshop_app/` command.
- I started the Maven Dependency-Check database update in the background using the `nohup mvn -B dependency-check:update-only` command.
- I redirected the output to `dc-update.log` to save the update logs.
- Finally, I used the `tail -f ~/dc-update.log` command to monitor the update progress in real time.

<img width="1301" height="383" alt="image" src="https://github.com/user-attachments/assets/7e8a7e7c-c23a-4e30-bb09-ddff424cf0e3" />


# Step3:

- I used the `mvn dependency:tree` command to display all the dependencies used in the project.

<img width="1920" height="1080" alt="Screenshot (229)" src="https://github.com/user-attachments/assets/0974f36a-a2a4-4678-b41a-e63a2ded4bfc" />

# Step4:
- I used the `grep -A 25 "<artifactId>dependency-check-maven" pom.xml` command to check the OWASP Dependency-Check plugin configuration in the Maven project.
- I verified the plugin details and its configuration before performing the vulnerability scan.
- I used the `mvn -B dependency-check:check -DautoUpdate=false` command to scan the project dependencies for known security vulnerabilities.
- I checked the scan results to identify vulnerable libraries using the previously downloaded NVD database.

<img width="1920" height="1080" alt="Screenshot (230)" src="https://github.com/user-attachments/assets/a4e8f2d2-6024-4a0d-9156-5e55d3a0d3e5" />

# Step5:
- we will get build failure
- I used the `jq` command to read and filter the `dependency-check-report.json` file.
- I extracted the dependencies that contain reported vulnerabilities.
- I displayed the dependency file name, vulnerability ID, severity level and CVSS v3 base score.
- This helped me identify and understand the security risks associated with vulnerable project dependencies.

<img width="1920" height="1080" alt="Screenshot (231)" src="https://github.com/user-attachments/assets/df27a7ac-788a-4600-a73d-f2d08f1959b9" />

# Step6:
- I used the `grep -n -B2 -A1` command to locate the existing version `1.9` in the `pom.xml` file.
- I used the `sed -i` command to replace version `1.9` with `1.15.0`.
- I verified the updated version using the `grep` command.
- I checked the available Tomcat 10.1 versions using `curl` and filtered the results using `grep` and `tail`.
- I created a backup of the Maven configuration file using `cp pom.xml pom.xml.bak`.
- I added the Tomcat version `10.1.60` to the `pom.xml` file using the `sed` command.
- I used `mvn -B dependency:tree | grep tomcat-embed-core` to check the Tomcat dependency version.
- I checked the available Spring Framework 7.1 versions using `curl`, `grep` and `tail`.

## Configuring Dependency Suppressions

- I opened the `pom.xml` file using the `nano` command to review the Maven configuration.
- I created a `dependency-check-suppressions.xml` file using the `cat` command.
- I added suppression rules for the listed Spring Framework CVEs.
- I configured the suppression file in the OWASP Dependency-Check plugin using the `sed` command.
- Finally, I used the `diff pom.xml.bak pom.xml` command to compare the original and updated Maven configuration files.

<img width="1920" height="1080" alt="Screenshot (232)" src="https://github.com/user-attachments/assets/57706a76-2ccb-437f-b4ef-bbda382a16fc" />

# Step7:

- ls to check if we got pom.xml.bak
- I used the `mvn -B clean verify dependency-check:check -DautoUpdate=false` command to clean and verify the Maven project and scan its dependencies for known security vulnerabilities.

<img width="1920" height="1080" alt="Screenshot (233)" src="https://github.com/user-attachments/assets/01e1cf1a-bce1-4a77-a341-510238702c63" />

# Step8:
- Finally we will get build success
- I used the `jq` command to check the updated `dependency-check-report.json` file and verify whether the reported vulnerabilities were reduced or resolved.

<img width="1920" height="1080" alt="Screenshot (234)" src="https://github.com/user-attachments/assets/f63cb1a2-69fc-4234-9763-a64625c8d617" />

## Conclusion

Through this practical implementation, I learned how to use OWASP Dependency-Check to identify and analyze security vulnerabilities in the `hackathon-app` project. I performed Maven dependency analysis, checked vulnerable libraries, updated dependency versions in the `pom.xml` file, and configured suppression rules for specific CVEs. After making the changes, I executed the Maven build and performed another vulnerability scan using the JSON report to verify the results. This practical helped me understand the importance of secure dependency management, vulnerability detection, and maintaining application security as part of the DevSecOps process.
