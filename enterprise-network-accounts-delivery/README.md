
1. Project requirements
   - Two departments: ACCOUNTS and DELIVERY.
   - - At least 2 PCs in each department.
   - Appropriate switches and routers.
   - Network address: 192.168.40.0.
   - Configure IP addresses, subnet masks, and default gateways.
   - Connect devices using appropriate cables.
   - PCs in DELIVERY must successfully ping PCs in ACCOUNTS.
2. Network topology
   <img width="2560" height="1380" alt="image" src="https://github.com/user-attachments/assets/61ee649a-9975-439f-acfd-19f76f73d922" />
3. IP addressing
   Accounts Gateway	192.168.40.1	/25
   Accounts PC1	192.168.40.2	/25
   Accounts PC2	192.168.40.3	/25
   Accounts Printer 192.168.40.4 /25
   Delivery Gateway	192.168.40.129	/25
   Delivery PC1	192.168.40.130 /25
   Delivery PC2	192.168.40.131	/25
   Delivery Printer 192.168.40.132 /25
   Subnet mask: 255.255.255.128
4.Testing
  Account PC0 to Delivery PC2 and printer
 <img width="780" height="665" alt="image" src="https://github.com/user-attachments/assets/d166cc15-8fe8-46cd-b213-9b24a1535173" />
