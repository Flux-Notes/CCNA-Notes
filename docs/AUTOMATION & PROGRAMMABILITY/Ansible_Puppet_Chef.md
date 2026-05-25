# 63. ANSIBLE, PUPPET, AND CHEF

CONFIGURATION DRIFT

- CONFIGURATION DRIFT is when individual changes made over time causes a device’s configuration to deviate from the standard / correct configurations as defined by the company
    - Although each device will have unique parts of its configurations (IP Addresses, hostname, etc) most of a device’s configuration is usually defined in standard templates designed by the network architects / engineers of the company
    - As individual engineers make changes to devices (for example, to troubleshoot and fix network issues, test configurations, etc), the configuration of a device can drift away from the standard.
    - Records of these individual changes and their reasons aren’t kept
    - This can lead to future issues
- Even without automation tools, it is best to have standard configuration management practices.
    - When a change is made, save the config as a text file and place it in a shared folder
        - A standard naming system like (*hostname_yyyymmdd)* might be used.
        - There are flaws to this system, as an engineer might forget to place the new config in the folder after making changes. Which one should be considered the “CORRECT” config?
        - Even if configurations are properly saved like this, it doesn’t guarantee that the configurations actually match the standard
---

CONFIGURATION PROVISIONING

- CONFIGURATION PROVISIONING refers to how configuration changes are applied to devices
    - This includes configuring new devices, too
- Traditionally, configuration provisioning is done by connecting to devices one-by-one via SSH
    - This is not practical in large networks
- Configuration management tools like Ansible, Puppet, and Chef allow us to make changes to devices on a mass scale with a fraction of time and effort.

- TWO ESSENTIAL COMPONENTS:
    - Templates
    - Variables

![image](https://github.com/psaumur/CCNA/assets/106411237/0c74b2a6-1ce7-4758-b6b8-340594d567c3)

---

INTRO TO CONFIGURATION MANAGEMENT TOOLS

- CONFIGURATION MANAGEMENT TOOLS are network automation tools that facilitate the centralized control of large numbers of network devices
- The option you need to be aware of for the CCNA are Ansible, Puppet, and Chef
- These tools were originally developed after the rise of VMs, to enable server system admins to automate the process of creating, configuring, and removing VMs
    - However, they are also widely used to manage network devices
    
- These tools can be used to perform tasks such as :
    - Generate configurations for new devices on a large scale
    - Perform configuration changes on devices (all devices in your network, or certain subset of devices)
    - Check device configurations for compliance with defined standards
    - Compare configurations between devices, and between different versions of configurations on the same device

![image](https://github.com/psaumur/CCNA/assets/106411237/f9eb7783-5e42-4cfe-aec8-8b57cd316f4d)

---

ANSIBLE 

- ANSIBLE is a configuration management tool owned by Red Hat
- Ansible itself is written in Python
- Ansible is *agentless*
    - It doesn’t require any special software to run on the managed devices
- Ansible uses SSH to connect to devices, make configuration changes, extract info, etc
- Ansible uses a *push* model. The Ansible server (Control node) uses SSH to connect to managed devices and *push* configuration changes to them
    - Puppet and Chef use a *pull* model
    
- After installing Ansible itself, you must create several text files:
    - PLAYBOOKS :
        - These files are “blueprints of automation tasks”
        - They outline the logic and actions of the tasks that Ansible should do
        - Written in YAML
    - INVENTORY :
        - These files list the devices that will be managed by Ansible, as well as characteristics of each device such as their device role (Access Switch, Core Switch, WAN Router, Firewall, etc.)
        - Written in INI, YAML, or other formats
    - TEMPLATES :
        - These files represent a device’s configuration file, but specific values for variables are not provided.
        - Written in JINJA2 format
    - VARIABLES :
        - These files list variables and their values.
        - These values are substituted into the templates to create complete configuration files.
        - Written in YAML

![image](https://github.com/psaumur/CCNA/assets/106411237/ba2a68b5-7661-4eff-bd5f-8c32bde354da)

---

PUPPET 

- PUPPET is a configuration management tool written in RUBY
- Puppet is typically agent-based
    - Specific software must be installed on the managed devices
    - Not all Cisco devices support a Puppet agent
    
- It CAN be run *agentless,* in which a proxy agent runs on an external host, and a proxy agent uses SSH to connect to the managed devices and communicate with them
- The Puppet server is called the “Puppet master”
- Puppet uses a PULL model (clients “pull” configurations from the Puppet master)
    - Clients use TCP 8140 to communicate with the Puppet master
- Instead of YAML, it uses a proprietary language for files
- Text files required on the Puppet master include:
    - MANIFEST :
        - The file defines the desired configuration state of a network device
    - TEMPLATES :
        - Similar to Ansible templates.
        - Used to generate MANIFESTS

![image](https://github.com/psaumur/CCNA/assets/106411237/ec26ad33-7534-4f15-93f0-4557337bfaec)

---

CHEF

- CHEF is a configuration management tool written in RUBY
- CHEF is Agent-Based
    - Specific software must be installed on the managed devices
    - Not all Cisco devices support a CHEF agent
- CHEF uses a PULL model
- The server uses TCP 10002 to send configurations to clients
- Files use a DSL (Domain-Specific Language) based on Ruby
- Text files used by CHEF include:
    - RESOURCES :
        - The “ingredients” in a RECIPE.
        - Configuration objects managed by CHEF
    - RECIPES :
        - The “recipes” in a COOKBOOK.
        - Outlines the logic and actions of the tasks performed on the resources
    - COOKBOOKS :
        - A set of related RECIPES grouped together
    - RUN-LIST :
        - An ordered list of RECIPES that are run to bring a device to the desired configuration state

![image](https://github.com/psaumur/CCNA/assets/106411237/eaf5be1b-3635-4806-bb7a-f397ffa1b411)

---

MEMORIZE THIS CHART FOR THE CCNA

![image](https://github.com/psaumur/CCNA/assets/106411237/a4d212e6-df46-45d1-a2ca-3e55220c4b5c)

## TERRAFORM

- TERRAFORM is an open-source, Infrastructure as Code (IaC) provisioning tool developed by HashiCorp.
- It is designed to provision, manage, and scale infrastructure resources across various cloud platforms (AWS, Azure, GCP) as well as on-premise infrastructure.
- Terraform is **declarative**. You define the desired end state of your infrastructure, and Terraform determines the steps required to transition the current state to the desired state.
- Terraform is written in Go and uses **HCL (HashiCorp Configuration Language)** to write configurations.

---

### HOW TERRAFORM DIFFERS FROM ANSIBLE/PUPPET/CHEF
- **Provisioning vs Configuration Management:**
    - Terraform is primarily a **provisioning tool**. It is used to create, destroy, and lifecycle-manage the core infrastructure (e.g., VMs, subnets, routers, firewalls, load balancers, DNS records).
    - Ansible, Puppet, and Chef are **configuration management tools**. They are used to manage the software, files, services, and configurations *inside* the OS or on the devices once they have already been provisioned.
- **State Management:**
    - Terraform is stateful and relies on a **state file** to keep track of managed infrastructure.
    - Ansible is stateless and does not maintain a file tracking what it previously configured.
- **Push vs Pull:**
    - Ansible uses a Push model; Puppet/Chef use a Pull model.
    - Terraform is **API-driven** (orchestration). It translates your HCL configuration into REST API requests to communicate directly with platforms (using a push-like mechanism through provider APIs).

---

### INFRASTRUCTURE AS CODE (IaC) CONCEPT
- Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through machine-readable definition files (code), rather than manual hardware configuration or interactive configuration tools.
- **Benefits of IaC:**
    - **Speed and Efficiency:** Rapid deployments of complex environments.
    - **Consistency:** Eliminates human error and differences between test/production environments.
    - **Version Control:** Infrastructure configuration files can be committed to Git, enabling rollbacks, pull requests, and audit logs of changes.
    - **Reusability:** Templates can be shared and deployed repeatedly across different regions or tenants.

---

### HCL (HASHICORP CONFIGURATION LANGUAGE) BASICS
- HCL is designed to be human-readable and machine-friendly.
- A typical HCL file (.tf) consists of blocks, arguments, and expressions:

```hcl
! Example HCL syntax
provider "aws" {
  region = "us-west-2"
}

resource "aws_vpc" "ccna_vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "CCNA-Notes-VPC"
  }
}
```

- **Blocks:** Container objects (e.g., `provider`, `resource`).
- **Arguments:** Assign a value to a name (e.g., `cidr_block = "10.0.0.0/16"`).
- **Labels:** Follow the block type (e.g., `"aws_vpc"` is the resource type, and `"ccna_vpc"` is the local resource name).

---

### TERRAFORM VS ANSIBLE FOR NETWORK AUTOMATION

| Comparison Feature | Terraform | Ansible |
| --- | --- | --- |
| **Primary Focus** | Infrastructure Provisioning & Orchestration | Device Configuration & Task Automation |
| **State File** | Yes (tracks actual state in `terraform.tfstate`) | No (assumes state or performs ad-hoc checks) |
| **Language** | HCL (HashiCorp Configuration Language) | YAML (Yet Another Markup Language) |
| **Device Interaction** | REST APIs / SDKs via Providers | SSH (Netconf/Restconf) / Ansible modules |
| **Best Used For** | Spin up cloud networks, VPCs, subnets, VM routers | Configure VLANs, interfaces, routing on switches |

- **Best Practice:** Many modern DevOps and NetDevOps teams use both tools together:
    1. **Terraform** is used to build the physical/virtual network topology (creating the routing tables, VPC subnets, and starting the virtual routers/switches).
    2. **Ansible** is then used to connect inside the routers/switches to configure interface parameters, access-lists, OSPF settings, and NTP servers.

---

### KEY TERMS TO MEMORIZE
- **PROVIDERS:** Plugins that translate HCL resource declarations into API calls to interface with specific cloud/network platforms (e.g., `aws`, `azure`, `iosxe`, `aci`).
- **RESOURCES:** The physical or virtual components of your infrastructure defined in code (e.g., a subnet, an interface, a VM, a security rule).
- **STATE FILE:** A JSON file (`terraform.tfstate`) that acts as Terraform's database. It maps your configuration code directly to real-world resources and stores metadata about the infrastructure.

