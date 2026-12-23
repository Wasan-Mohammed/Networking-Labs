## Enterprise-network-accounts-delivery
## Project requirements
   - Two departments: ACCOUNTS and DELIVERY.
   - At least 2 PCs in each department.
   - Appropriate switches and routers.
   - Network address: 192.168.40.0.
   - Configure IP addresses, subnet masks, and default gateways.
   - Connect devices using appropriate cables.
   - PCs in DELIVERY must successfully ping PCs in ACCOUNTS.
## Network topology
   <img width="2560" height="1380" alt="image" src="https://github.com/user-attachments/assets/61ee649a-9975-439f-acfd-19f76f73d922" /> 
## IP Addressing

Subnet Mask: `255.255.255.128`

| Device | Department | IP Address | Prefix |
|---|---|---|---|
| Gateway | Accounts | 192.168.40.1 | /25 |
| PC1 | Accounts | 192.168.40.2 | /25 |
| PC2 | Accounts | 192.168.40.3 | /25 |
| Printer | Accounts | 192.168.40.4 | /25 |
| Gateway | Delivery | 192.168.40.129 | /25 |
| PC1 | Delivery | 192.168.40.130 | /25 |
| PC2 | Delivery | 192.168.40.131 | /25 |
| Printer | Delivery | 192.168.40.132 | /25 |
<img width="780" height="665" alt="image" src="https://github.com/user-attachments/assets/cdb126d6-95b6-4d4f-94b6-7599c3099cc2" />


## Testing
  Account PC0 to Delivery PC2 and printer
  <img width="780" height="665" alt="image" src="https://github.com/user-attachments/assets/d166cc15-8fe8-46cd-b213-9b24a1535173" />
