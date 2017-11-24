Welcome to the oracle wiki!
alter user system identified by edmin;
create user student identified by hello;

GRANT create session TO student;
GRANT create table TO student;
GRANT create view TO student;
GRANT create any trigger TO student;
GRANT create any procedure TO student;
GRANT create sequence TO student;
GRANT create synonym TO student;

alter user student default tablespace tbs_perm_01;

alter user student temporary tablespace tbs_temp_01;
ALTER USER student QUOTA UNLIMITED ON tbs_perm_01;
CREATE TABLESPACE tbs_perm_01
  DATAFILE 'tbs_perm_01.dat' 
    SIZE 10M
    REUSE
    AUTOEXTEND ON NEXT 10M MAXSIZE 200M;
--drop tablespace tbs_temp_01;
CREATE TEMPORARY TABLESPACE tbs_temp_01
  TEMPFILE 'tbs_temp_01.dbf'
    SIZE 5M
    AUTOEXTEND ON;
    
grant select_catalog_role to student;
grant select any dictionary to student;    