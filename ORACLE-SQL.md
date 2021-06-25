CommandS:

    CREATE TABLE customers  
        ( customer_id number(10) NOT NULL,  
         customer_name varchar2(50) NOT NULL,  
        city varchar2(50),  
        CONSTRAINT customers_pk PRIMARY KEY (customer_id)  
       ); 


    CREATE TABLE STATION(
        ID number not null,
        city varchar(21),
        state varchar(22),
        lat_n number,
        long_n number,
        primary key(ID)
     ); 


***
//Create table Station

CREATE TABLE STATION(
  ID number not null,
  city varchar(21),
state varchar(22),
lat_n number,
long_n number,
  PRIMARY KEY(ID)
); 

/*Insert statement for station*/

insert into STATION(ID,city,state,lat_n,long_n) VALUES(603,"Sandy Hook","CT",72.3374801,148.240077);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(478,"Tipton","IN",33.547927,97.9428604);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(619,"Arlington","CO",75.1799308,92.9461589);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(711,"Turner","AR",50.2438053,101.458016);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(839,"Slidell","LA",85.322703,151.874328);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(411,"Negreet","LA",98.9707194,105.337612);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(588,"Glencoe","KY",46.3873924,136.042703);
insert into STATION(ID,city,state,lat_n,long_n) VALUES(665,"Chelsea","IA",98.7221094,59.68913);

insert into STATION(ID,city,state,lat_n,long_n) VALUES(342,"Chignik Lagoon","AK",103.199526,153.008427);

      



