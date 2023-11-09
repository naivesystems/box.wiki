### Buy ECS

Path: Console -> Elastic Cloud Server -> Buy ECS

1. Configure Basic Settings

Region: ECSs in CN (except HK) may suffer from slow download speed.

Specifications: General computing -> 16 GB (this is the minimum requirement)

Image: Public Image -> AlmaLinux 9

2. Configure Network

Security Group: change to default or sys-FullAccess

EIP: Auto assign (You can also use existing EIP as needed)

After confirming all configurations, ssh into the ECS or 'Remote login' as root to continue.

### Installation

Follow the instructions in [[AlmaLinux or Fedora or RHEL]]