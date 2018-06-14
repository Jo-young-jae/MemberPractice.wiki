create table board_test(
            seq number not null,
            title varchar(100) not null,
            no varchar(20) primary key,
            contents varchar(1000) not null,
            writer varchar(20) not null,
            write_date date not null
        );
        
        
        
        create sequence board_test_seq
        start with 1
        increment by 1
        nomaxvalue
        nocache;