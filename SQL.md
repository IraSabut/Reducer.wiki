# Welcome to the Reducer wiki!
## TABLES

"CREATE TABLE USERS ("
                + "ID_USER SERIAL, "
                + "USERNAME  VARCHAR(20) NOT NULL, "
                + "PASSWORD  VARCHAR(20) NOT NULL, "
                +"ROLE_ID INT,"
                + "PRIMARY KEY (ID_USER) "
                + ")";


"CREATE TABLE ALERT ("
                + "ID_ALERT SERIAL, "
                + "ALERT  VARCHAR(50) NOT NULL, "
                + "SHORT_ALERT  VARCHAR(20) NOT NULL, "
                + "DESCRIPTION  VARCHAR(120) NOT NULL, "
                + "VIEWS  INT , "
                + "ID_TAG  INT , "
                + "ID_USER INT , "
                + "PRIMARY KEY (ID_ALERT) "
                + ")";


"CREATE TABLE TAG ("
                + "ID_TAG SERIAL, "
                + "TAG_NAME  VARCHAR(50) NOT NULL, "
                + "PRIMARY KEY (ID_TAG) "
                + ")";



"CREATE TABLE ROLE ("
                + "ID_ROLE SERIAL, "
                + "ROLE  VARCHAR(20) NOT NULL, "
                + "USERNAME  VARCHAR(20) NOT NULL, "
                + "ID_USER  INT , "
                + "PRIMARY KEY (ID_ROLE) "
                + ")";