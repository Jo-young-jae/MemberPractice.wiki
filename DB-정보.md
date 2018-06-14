create table members(
     seq number not null,
      id varchar(20) primary key,
      pw varchar(20) not null,
      name varchar(20) not null,
      email varchar(20) not null,
      phone varchar(20) not null
      );
      
      create sequence members_seq
      start with 1
      increment by 1
      nomaxvalue
      nocache;
