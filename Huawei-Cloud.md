### Buy ECS

Path: Console -> Elastic Cloud Server -> Buy ECS

1. Configure Basic Settings

Region: ECSs in CN (except HK) may suffer from slow download speeds.

Specifications: General computing -> 16 GB (this is the minimum requirement)

Image: Public image -> AlmaLinux 9

2. Configure Network

Security Group: change to 'default' or 'Sys-FullAccess'

EIP: Auto assign (You can also use an existing EIP as needed.)

After confirming all configurations, ssh into the ECS or 'Remote login' as root to continue.

### Installation

Follow the instructions in [[AlmaLinux or Fedora or RHEL]]