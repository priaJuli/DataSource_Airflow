# How to include mysql configuration

Run exec the running container. 

And copy - paste the my.cnf file and paste to /etc/mysql/conf.d/my.cnf

And restart the container.

# Airflow check related dags id for mysql

airflow tasks clear create_table_structure --only-failed

airflow dags clear create_table_structure --only-failed


airflow tasks clear create_table_structure --state queued