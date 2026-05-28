-- Create user with plaintext password
CREATE USER developer IDENTIFIED WITH plaintext_password BY 'DevPass123!';

-- Recommended: Create user with SHA256 hashed password
CREATE USER analyst IDENTIFIED WITH sha256_password BY 'AnalystPass123!';

-- Change a user's password
ALTER USER analyst IDENTIFIED WITH sha256_password BY 'NewSecurePass456!';

-- Rename a user
RENAME USER developer TO lead_dev;

DROP USER IF EXISTS lead_dev;

-- Allow access ONLY from a specific IP address
CREATE USER security_audit IDENTIFIED WITH sha256_password BY 'Pass123!' HOST IP '192.168.1.50';

-- Allow access from any IP matching a subnet mask (e.g., internal Docker bridge network)
CREATE USER airflow_worker IDENTIFIED WITH sha256_password BY 'Pass123!' HOST IP '172.18.0.0/16';

-- Allow access from a specific domain name regular expression
CREATE USER external_app IDENTIFIED WITH sha256_password BY 'Pass123!' HOST REGEXP '.*\\.yourcompany\\.com';

-- Allow access from absolutely anywhere (Default behavior if HOST is omitted)
CREATE USER airflow_admin IDENTIFIED WITH sha256_password BY 'Airflow123!' HOST ANY;
GRANT CURRENT GRANTS ON *.* TO airflow_admin WITH GRANT OPTION;


-- Lock down an existing user to local access only
ALTER USER analyst HOST LOCAL;

-- Add a new network subnet to an existing user
ALTER USER airflow_worker HOST IP '172.18.0.0/16', IP '10.0.0.0/24';

-- Grant broad global administrative rights (similar to root)
GRANT CURRENT GRANTS ON *.* TO admin_user WITH GRANT OPTION;

-- Grant standard Read/Write privileges on a specific analytical database
GRANT SELECT, INSERT, ALTER, CREATE ON analytics.* TO analyst;

-- Grant read-only access to a single specific logging table
GRANT SELECT ON analytics.events TO viewer_user;

-- Revoke specific manipulation permissions
REVOKE ALTER, CREATE ON analytics.* FROM analyst;

-- 1. Create the role container
CREATE ROLE data_scientist;

-- 2. Assign permissions directly to the role
GRANT SELECT ON analytics.* TO data_scientist;

-- 3. Bind users to that role matrix
GRANT data_scientist TO analyst;

-- List all configured system users
SELECT name, id, storage, auth_type, host_ip, host_regexp FROM system.users;

-- Show current user session context identity
SELECT currentUser(), currentProfiles();

-- Show EXACTLY what permissions a specific user has active right now
SHOW GRANTS FOR analyst;

-- List all active client connections with their source IPs and requested ports
SELECT user, client_address, client_port, interface, client_hostname 
FROM system.processes 
WHERE user != 'default';