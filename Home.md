Welcome to the storehouse wiki!

# How to create an Administrator user?
For the security reason, it is not possible to create a system administrator account from the REST interface. The only way is to add it directly through the database.

All the password in the database are encrypted. When inserting an Administrator account, you need to encrypt the password first. There is already a utility class [PasswordUtils.java](https://github.com/jiafanzhou/storehouse/blob/master/storehouse-app/storehouse-model/src/main/java/com/storehouse/app/common/utils/PasswordUtils.java) that can be used to generate an encrypted password.

Only you generated the password, log into the database, and add an Admin user via sql, as below:

`insert into storehouse_user (created_at, name, email, password, type) values (current_timestamp, 'Admin', 'admin@domain.com', '73l8gRjwLftklgfdXT+MdiMEjJwGPVMsyVxe16iYpk8=', 'EMPLOYEE');
insert into storehouse_user_role (user_id, role) values((select id from storehouse_user where email = 'admin@domain.com'), 'EMPLOYEE');
insert into storehouse_user_role (user_id, role) values((select id from storehouse_user where email = 'admin@domain.com'), 'ADMIN');`

You need to the above 3 SQL statements to insert an Administrator account.

