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

**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 