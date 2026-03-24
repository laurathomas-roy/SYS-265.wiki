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


## Configuring Certs


## Windows Admin Center


**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 