### Buy an ECS

Path: Console -> Elastic Cloud Server -> Buy ECS

**Configure Basic Settings**

Region: Choose the location of the ECS. ECSs in CN (except HK) may suffer from slow download speeds.

Specifications: 'General computing' -> a type with 16 GB memory  (this is the minimum requirement)

Image: 'Public image' -> AlmaLinux 9.

**Configure Network**

Security Group: Change to 'default' or 'Sys-FullAccess', or you can specify a security group following the network settings in [[AWS]].

EIP: 'Auto assign'. You can also use an existing EIP as needed.

### Installation

ssh into the ECS or 'Remote login' as root.

Follow the instructions in [[AlmaLinux or Fedora or RHEL]]