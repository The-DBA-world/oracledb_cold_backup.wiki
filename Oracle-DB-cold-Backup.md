Welcome to the oracledb_cold_backup wiki!

This script is interactive and will take cold ab

````sql
[oracle@localhost Backup]$ sh cold_backup.sh

===============================================
This script Takes a COLD BACKUP for a database.
===============================================


Enter the Backup location: [Full Path]
-------------------------
/u02/Backup

Backup Location Validated.


Creating Cold Backup and Cold Restore Scripts ...
echo "Shutting Down Database ORCL21C ... [Ctrl+c to CANCEL]"
echo "[5]"
sleep 1
echo "[4]"
sleep 1
echo "[3]"
sleep 1
echo "[2]"
sleep 1
echo "[1]"
sleep 1
echo "SHUTTING DOWN NOW ..."
sleep 3
echo ""
/u01/app/oracle/product/21.0.0.0/db_home/bin/sqlplus -S "/ as sysdba" <<EOF
shutdown immediate
EOF
echo "Database SHUTDOWN SUCCESFULLY."
sleep 1
echo
echo "Starting DB FILES copy ..."
echo
echo "************************"
echo "DON'T CLOSE THIS SESSION, Once the BACKUP JOB is DONE, it will return you back to the PROMPT."
echo "************************"
echo
sleep 1

echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/controlfile/o1_mf_ktcp5c7l_.ctl /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp3m4d_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp4pxs_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp56by_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp6msl_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp6msv_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_users_ktcp57gk_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp6msz_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_system_ktcppb7v_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_sysaux_ktcppb8c_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_undotbs1_ktcppb8g_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_users_ktcppqo7_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_system_ktcppryg_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_sysaux_ktcpprz3_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_undotbs1_ktcpprz4_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_users_ktcpqq93_.dbf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_3_ktcp5d3q_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_2_ktcp5cnh_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_1_ktcp5ch2_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_4_ktct5hct_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_5_ktct5j3m_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
cp -vpf /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_6_ktct5jp8_.log /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10 ; echo -ne '...'
touch /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/verifier.log
echo
echo ""
echo "Restoring Database [ORCL21C] from Cold Backup [ORCL21C_2023-04-10] ..."
sleep 1
echo ""
echo "ARE YOU SURE YOU WANT TO RESTORE DATABASE [ORCL21C] ? [Y|N] [N]"
while read ANS
do
case $ANS in
y|Y|yes|YES|Yes) echo "RESTORATION JOB STARTED ...";break ;;
""|n|N|no|NO|No) echo "Script Terminated.";exit;break ;;
*) echo "Please enter a VALID answer [Y|N]" ;;
esac
done
ORACLE_SID=ORCL21C
export ORACLE_SID
echo "Shutting Down Database ORCL21C ... [Ctrl+c to CANCEL]"
echo "[5]"
sleep 1
echo "[4]"
sleep 1
echo "[3]"
sleep 1
echo "[2]"
sleep 1
echo "[1]"
sleep 1
echo "SHUTTING DOWN NOW ..."
sleep 3
echo ""
/u01/app/oracle/product/21.0.0.0/db_home/bin/sqlplus -S "/ as sysdba" <<EOF
shutdown immediate
EOF

echo "Restoration Job Started ..."
echo ""
echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_ktcp5c7l_.ctl  /u01/Oracle_datafiles/ORCL21C/controlfile/o1_mf_ktcp5c7l_.ctl ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcp3m4d_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp3m4d_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcp4pxs_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp4pxs_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcp56by_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp56by_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcp6msl_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp6msl_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcp6msv_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp6msv_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcp57gk_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_users_ktcp57gk_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcp6msz_.dbf  /u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp6msz_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcppb7v_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_system_ktcppb7v_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcppb8c_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_sysaux_ktcppb8c_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcppb8g_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_undotbs1_ktcppb8g_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcppqo7_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_users_ktcppqo7_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcppryg_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_system_ktcppryg_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcpprz3_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_sysaux_ktcpprz3_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcpprz4_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_undotbs1_ktcpprz4_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcpqq93_.dbf  /u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_users_ktcpqq93_.dbf ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_3_ktcp5d3q_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_3_ktcp5d3q_.log ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_2_ktcp5cnh_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_2_ktcp5cnh_.log ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_1_ktcp5ch2_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_1_ktcp5ch2_.log ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_4_ktct5hct_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_4_ktct5hct_.log ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_5_ktct5j3m_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_5_ktct5j3m_.log ; echo -ne '...'
cp -vpf /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_6_ktct5jp8_.log  /u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_6_ktct5jp8_.log ; echo -ne '...'
echo
/u01/app/oracle/product/21.0.0.0/db_home/bin/sqlplus -S "/ as sysdba" <<EOF
startup
PROMPT
PROMPT Adding TEMPFILES TO TEMPORARY TABLESPACES...
ALTER DATABASE TEMPFILE '/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_temp_ktcp5hf6_.tmp' DROP;
ALTER TABLESPACE TEMP ADD TEMPFILE '/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_temp_ktcp5hf6_.tmp' REUSE;
EOF
VAL1=$(/u01/app/oracle/product/21.0.0.0/db_home/bin/sqlplus -s '/ as sysdba' << EOF
set heading off echo off feedback off termout off
select status from v\$instance;
EOF
)
VAL2=`echo $VAL1 | perl -lpe'$_ = reverse' |awk '{print $1}'|perl -lpe'$_ = reverse'`
case ${VAL2} in "OPEN")
echo "******************************************************"
echo "Database [ORCL21C] has been Restored Successfully."
echo "Database [ORCL21C] is UP."
echo "******************************************************"
echo
echo ;;
*)
echo "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
echo "Database [ORCL21C] CANNOT OPEN !"
echo "Please check the ALERTlOG and investigate."
echo "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
echo
echo ;;
esac

--------------------------------------------------------
Backup & Restore Scripts have been Created Successfully.
--------------------------------------------------------


Checking Other OPEN instances [RAC].

VERIFIED: Only ONE INSTANCE is RUNNING for Database [ORCL21C].

ARE YOU SURE TO SHUTDOWN DATABASE [ORCL21C] AND START THE COLD BACKUP JOB? [Y|N] [N]
y

COLD BACKUP PROCEDURE STARTED ...

Database [ORCL21C] Will SHUTDOWN within [5 Seconds] ... [To CANCEL press [Ctrl+c]]
[5]
[4]
[3]
[2]
[1]

Shutting Down Database [ORCL21C] ...
Backup Files will be Copied Under: [/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10] ...

Shutting Down Database ORCL21C ... [Ctrl+c to CANCEL]
[5]
[4]
[3]
[2]
[1]
SHUTTING DOWN NOW ...

Database closed.
Database dismounted.
ORACLE instance shut down.
Database SHUTDOWN SUCCESFULLY.

Starting DB FILES copy ...

************************
DON'T CLOSE THIS SESSION, Once the BACKUP JOB is DONE, it will return you back to the PROMPT.
************************

...‘/u01/Oracle_datafiles/ORCL21C/controlfile/o1_mf_ktcp5c7l_.ctl’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_ktcp5c7l_.ctl’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp3m4d_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcp3m4d_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp4pxs_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcp4pxs_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp56by_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcp56by_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_system_ktcp6msl_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcp6msl_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_sysaux_ktcp6msv_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcp6msv_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_users_ktcp57gk_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcp57gk_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/datafile/o1_mf_undotbs1_ktcp6msz_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcp6msz_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_system_ktcppb7v_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcppb7v_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_sysaux_ktcppb8c_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcppb8c_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_undotbs1_ktcppb8g_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcppb8g_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827DB007A538E0E055000000000001/datafile/o1_mf_users_ktcppqo7_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcppqo7_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_system_ktcppryg_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_system_ktcppryg_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_sysaux_ktcpprz3_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_sysaux_ktcpprz3_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_undotbs1_ktcpprz4_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_undotbs1_ktcpprz4_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/F0827E8FB15B38F7E055000000000001/datafile/o1_mf_users_ktcpqq93_.dbf’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_users_ktcpqq93_.dbf’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_3_ktcp5d3q_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_3_ktcp5d3q_.log’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_2_ktcp5cnh_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_2_ktcp5cnh_.log’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_1_ktcp5ch2_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_1_ktcp5ch2_.log’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_4_ktct5hct_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_4_ktct5hct_.log’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_5_ktct5j3m_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_5_ktct5j3m_.log’
...‘/u01/Oracle_datafiles/ORCL21C/onlinelog/o1_mf_6_ktct5jp8_.log’ -> ‘/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/o1_mf_6_ktct5jp8_.log’
...

Database Cold Backup is DONE.
Please Note that TEMP DATAFILES are NOT included in this Backup.

****************************************************************
COLD BACKUP files located under: /u02/Backup/COLDBACKUP_ORCL21C_2023-04-10
****************************************************************

****************************************************************
Later, To restore database  from this COLD BACKUP,
use this script to do that job automatically:
/u02/Backup/COLDBACKUP_ORCL21C_2023-04-10/Restore_Cold_Backup.sh
****************************************************************

Do You Want to STARTUP Database [ORCL21C]? [Y|N] [Y]
===========================================
y
STARTING UP DATABASE [ORCL21C] ...
ORACLE instance started.

Total System Global Area 2147482536 bytes
Fixed Size                  9706408 bytes
Variable Size            1753219072 bytes
Database Buffers          104857600 bytes
Redo Buffers              279699456 bytes
Database mounted.
Database opened.

[oracle@localhost Backup]$

````
