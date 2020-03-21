# Exam Preparation

[Foundation Training (Level 100)](https://www.oracle.com/cloud/iaas/training/foundation.html)

# 1. Identity and Access Management (IAM)

[Introduction to OCI Identity and Access Management](https://www.youtube.com/watch?v=DOx1bkCBu68)

[Example Scenario](https://docs.cloud.oracle.com/en-us/iaas/Content/Identity/Concepts/overview.htm#four)

[IAM Level 100](https://www.youtube.com/playlist?list=PLKCk3OyNwIzuuA-wq2rVuxUE13rPTvzQZ)

[Pdf Guide](https://www.oracle.com/a/ocom/docs/cloud/identity-access-management-100.pdf)

**Principals**– IAM users and Instance Principals

**Authentication** - IAM service authenticates a Principal by
* User name, Password
* API Signing Key
* Auth Tokens (do not expire)

**Authorization** - define specific privileges in policies and associating them with principals

A **compartment **is a collection of related resources (VCN, instances,..) that can be accessed only by
groups that have been given permission (by an administrator in your organization) 


## 1.1 Apply core Identity and Access Management components

**Users**

**Groups**

**Policies**

A document that specifies who can access which resources, and how. Access is granted at the group and compartment level, which means you can write a policy that gives a group a specific type of access within a specific compartment, or to the tenancy itself. If you give a group access to the tenancy, the group automatically gets the same type of access to all the compartments inside the tenancy. 

By default everything is denied and you can add Allow Rules

Policies that specify the compartment hierarchy down to the compartment being moved will automatically
be updated when the policy is attached to a shared ancestor of the current and target parent

**Instance principals**

The IAM service feature that enables instances to be authorized actors (or principals) to perform actions on service resources. Each compute instance has its own identity, and it authenticates using the certificates that are added to it. These certificates are automatically created, assigned to instances and rotated, preventing the need for you to distribute credentials to your hosts and rotate them


**Dynamic groups**

Dynamic groups allow you to group Oracle Cloud Infrastructure instances as principal actors, similar to user groups. You can then create policies to permit instances in these groups to make API calls against Oracle Cloud Infrastructure services. Membership in the group is determined by a set of criteria you define, called matching rules.

## 1.2 Explain resource locations

**IAM resource component**

Each Resource is a cloud object and has a unique ID (OCID)

[Regions and Availability Domains. This topic describes the physical and logical organization of Oracle Cloud Infrastructure resources](https://docs.cloud.oracle.com/en-us/iaas/Content/General/Concepts/regions.htm)

In general:

IAM resources are global.

DB Systems, instances, and volumes are specific to an availability domain. 

Everything else is regional. Exception: Subnets were originally designed to be specific to an availability domain. Now, you can create regional subnets, which are what Oracle recommends.

## 1.3 Design federation with various identity providers

**ADFS, IDCS, SAML**

## 1.4 Apply IAM, governance, and security best practices

[Best Practices for IAM in OCI](https://www.oracle.com/a/ocom/docs/best-practices-for-iam-on-oci.pdf)

**Audit**
• API calls are logged and made available to customers

Includes calls made via the Console, CLI, and SDKs

• API for listing audit events

New events available within 15 minutes. 90 days of history by default

Configurable up to 365 days (affects all regions and compartments)

• Searchable via the Console

**Data Encryption**

* Storage Encryption
* Database Encryption: At rest and in Transit
* Key Management

# 2 Networking
## 2.1 Apply design concepts related to VCN components

Including subnets, route tables, security lists, and DNS options

## 2.2 Describe Public and Private IP addresses and virtual NICs

Reserved Public and Private IP

## 2.3 Apply VCN connectivity options

Internet gateway, remote peering connections, and local peering gateways, NAT and service gateway

## 2.4 Understand remote network connectivity

VPN and FastConnect using Dynamic Routing Gateway (DRG), connecting to on-premises environments

## 2.5 Apply OCI Load Balancer concepts

Listeners, backend sets, health checks, public and private load balancers, high availability design practices

## 2.6 Apply OCI networking best practices

Load balancing, VCN peering, VPN, FastConnect,fault tolerance




