# Certificates and Certificate Authorities

In this lab, we created root and sub CAs, created custom cert templates, and deployed them for auto enrollment via GPO!

## IP Addresses

| Name                            | IP             |
|---------------------------------|----------------|
| WAN IP                          | 10.0.17.166/24 |
| LAN IP                          | 10.0.5.2/24    |
| Upstream Gateway                | 10.0.17.2/24   |
| ad01 IP                         | 10.0.5.5/24    |
| mgmt01 IP                       | 10.0.5.10/24   |
| controller01 IP                 | 10.0.5.90/24   |
| ansible1 IP                     | 10.0.5.91/24   |
| ansible2 IP                     | 10.0.5.92/24   |
| wks01 IP                        | 10.0.5.100/24  |
| Default Gateway (wks, ad, mgmt) | 10.0.5.2/24    |


# Reading
* **[Pro Active Directory Certificate Services](https://library.champlain.edu/record=b2352851)** (chp 13-17)
* **[Mastering Windows Server 2022](https://library.champlain.edu/record=b2419839)** (chp 06)

# Lab Procedure
## Preparation
CAs are paramount in creating the "web of trust" we use daily. We are going to create 2 CAs and deploy a custom certificate template for user auto enrollment via GPO!

## Installing a CA
I first navigated to "Add Roles and Features" on Server Manager. From there, I selected ad01 as my target, selecting the role as CA.

<img width="899" height="433" alt="image" src="https://github.com/user-attachments/assets/b92fc1ee-3535-461d-ab84-1a25ab091c58" />

I also included **Certification Authority Web Enrollment**, as per the reading suggested.

<img width="698" height="329" alt="image" src="https://github.com/user-attachments/assets/23b14abc-abee-4bb9-85bd-d19d4c175c38" />

After installing, I began to configure AD CS.

> make sure the -adm account is in the Enterprise Admins group before proceeding!!!!

<img width="389" height="269" alt="{9E292DC4-3A9C-4EF5-86B3-B21F8A1066D7}" src="https://github.com/user-attachments/assets/32cfda85-f8b5-4435-911f-125654f405b5" />

In the configuration setup:

    Use -adm credentials
    Select CA role
    Enterprise CA setup type
    Root CA (as the first CA)
    New private key: SHA512, 4096-bit length
    Make sure Common Name identifies me (default is good)
    Set validity to 7 years

<img width="482" height="295" alt="{00A8A17E-D31F-4164-AE9D-02A138C676F8}" src="https://github.com/user-attachments/assets/5a4110de-0547-4c01-ab54-3af27a4243b1" />

After configuration, I added the CA service feature on mgmt01:

<img width="756" height="399" alt="{521A660C-B846-4721-86BE-D6BAAE710523}" src="https://github.com/user-attachments/assets/a9a5006b-bb82-4519-ba9a-637aa6abb64f" />

From the Certificate Authority menu (right click AD), I can see my root CA's properties and view the certificate.

> the certificate is #0 as it's the first cert for the root CA, and it also has a self-signed cert!

<img width="999" height="536" alt="{BAF9A17E-C6A8-40DB-8C1F-E5DE8E5739B0}" src="https://github.com/user-attachments/assets/2aad2d12-0db4-4807-a49f-eaadd8ba2b8d" />

In the Certificate Details, I selected 'copy to file' and exported the cert file using the DER format onto a shared directory:

<img width="643" height="390" alt="{3D7CD589-C84B-47BB-A10C-CBDB67BB2C2A}" src="https://github.com/user-attachments/assets/da4d8b5d-45dd-4fa5-8658-2e1a136b48a5" />

## Installing a Subordinate CA
On mgmt01, I am going to create a Sub-CA, which is lower in hierarchy than the Root CA. I will use this actually issue certs (Root CAs are used to create Sub-CAs). This process starts similarly from the Root CA process, adding the AD CS role and selecting the CA and CA Web Enrollment Services. Next, configure AD CS:

    -adm account
    CA and CA Web Enrollment Role Services
    Enterprise CA
    Sub-CA
    New private key: SHA512, 4096-bit length
    Create a Cert Request to Root CA

<img width="591" height="454" alt="image" src="https://github.com/user-attachments/assets/7fb351a6-8db8-4bc5-b97a-4421f243ea02" />

<img width="1022" height="592" alt="image" src="https://github.com/user-attachments/assets/eab641b5-cf26-4fc0-9495-ec72a42876f9" />

## Configuring Certs
On the Sub-CA, I am going to create a custom cert from a template to set it up for auto enrollment. I began by opening its CA console and right-clicking Cert Templates to manage them:

<img width="655" height="431" alt="image" src="https://github.com/user-attachments/assets/47078e03-2f12-4920-8019-fb10f6f83d59" />

I then modified the User Template and named the copy "Champ Lab User." 

<img width="457" height="414" alt="image" src="https://github.com/user-attachments/assets/9fea2045-f323-450b-b062-8887db7dfdf3" />

Next, I edited the extensions to add the extension for Smart Card Logon:

<img width="536" height="369" alt="image" src="https://github.com/user-attachments/assets/c5fc7fa6-db99-4371-afdf-f873b9bd4ca7" />

I removed the email references from the Subject Name:

<img width="498" height="539" alt="image" src="https://github.com/user-attachments/assets/9750614e-6b75-4974-b4f8-64d4f1c339b0" />

Lastly, allow Authenticated Users Read/Enroll/Autoenroll permissions:

<img width="501" height="507" alt="image" src="https://github.com/user-attachments/assets/fe7db480-4bc9-4ca5-acd5-3493f83026bf" />

Back on the Sub-CA, I right clicked `Certificate Templates -> New -> Certificate Template to Issue` to issue the new Cert Template:

<img width="778" height="493" alt="image" src="https://github.com/user-attachments/assets/3de19875-1a3f-4902-b32f-469d1f099759" />

It's there now!

<img width="599" height="332" alt="image" src="https://github.com/user-attachments/assets/1a3ef74e-7a0d-4051-9693-0abc68c2fe10" />

### Group Policy

Now, time to create a new Group Policy named "Champ Lab Users" at Domain level. I edited it, navigating to `user -> policies -> windows settings -> security settings -> public key policies` to enable client auto enrollment, selecting every setting:

<img width="837" height="742" alt="image" src="https://github.com/user-attachments/assets/fd83d7b5-93fe-4790-979f-7a0d01b5ae5f" />

Now to test: I logged onto wks01 and ran PowerShell as Admin. I triggered the GPO updates using `gpupdate /force` and printed the applied GPOs using `gpresult /r`:

<img width="691" height="274" alt="image" src="https://github.com/user-attachments/assets/a9c15b9e-d414-4a63-b77e-148417d8aac6" />

Lastly, I found the newly auto-enrolled cert by adding the Certificate Snap-in via Microsoft Management Console (mmc):

<img width="1095" height="529" alt="image" src="https://github.com/user-attachments/assets/a3da78c2-656c-4023-a8c3-4cb5616054e1" />

## Windows Admin Center
Besides the Server Management Console, there is another alternative tool allowing host management, although this one relies upon web services (allows for greater flexibility)!

I first Downloaded Windows Admin Center 2019 Evaluation:

https://microsoft.com/en-us/evalcenter/download-windows-admin-center

> i had to install 2025... ugh

I installed WAC via Express setup, generating a self-signed cert and disabling updates. Upon finishing, I opened the page and logged in via my -adm account.

<img width="558" height="507" alt="image" src="https://github.com/user-attachments/assets/b644c6d3-7242-49e5-8be6-78aa76580717" />

> note: the username should be `LAURA\laura.thomas-roy-adm` for proper login

I added ad01 and wks01:

<img width="1209" height="379" alt="image" src="https://github.com/user-attachments/assets/c0d2da0a-ee6c-462d-942e-fc084a3bf107" />

I then installed AD+DNS extensions (in settings):

<img width="1125" height="476" alt="image" src="https://github.com/user-attachments/assets/3530eac3-e693-4ffe-921a-444a954222de" />

Lastly, I uninstalled Azure and Cluster extensions!

<img width="593" height="333" alt="image" src="https://github.com/user-attachments/assets/9d8ee051-5d77-42aa-9512-8b0539b920d5" />

I can now see my three hosts!

<img width="903" height="422" alt="image" src="https://github.com/user-attachments/assets/83b19a47-6ff3-41b7-9a40-931ecbe31cf2" />

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* Not too hard, I just don't like Windows anymore after the Devops lab (I've been slowly hating it more and more every day). No notes! Cool to learn more about AD GPO and CAs!