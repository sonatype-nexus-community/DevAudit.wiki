This page is for collaboratively documenting configuration rules for the MySQL server. The format for each part is

Rule Id. Title

XPath 

Summary

Details
This section can be a more detailed description of the rules.

Resolution

---

## 1. mysqld runs as the root user
###XPath
    not(boolean(/MySQL/mysqld/user)) or /MySQL/mysqld/user='root'
###Summary
mysqld can (and should) be run as an ordinary, unprivileged user. You can create a separate Unix account named mysql to make everything even more secure. Use this account only for administering MySQL.           
###Resolution: 
Create an ordinary, unnprivileged user account called mysql (or a name of your choice.
Add a user=mysql key value to the [mysqld] section of your configuration file.
###Urls
https://dev.mysql.com/doc/refman/5.7/en/security-against-attack.html