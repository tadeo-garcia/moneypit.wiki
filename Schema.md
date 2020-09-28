CREATE TABLE registered_user (
  id int  NOT NULL,
  login_id varchar(16) NOT NULL,
  last_name varchar(255) NOT NULL,
  first_name varchar(255) NOT NULL,
  dob varchar(255) NULL,
  primary_email varchar(64) NOT NULL, 
  cell_number varchar(16)  NULL,
  organization_name varchar(255) NULL,
  PRIMARY KEY (id)
) ;

CREATE TABLE project (
  id int  NOT NULL,
  owner_id int NOT NULL,
  title varchar(255) NOT NULL,
  full_description text NULL,
  attachment varchar,
  pledge_goal int(10) NOT NULL default 0,
  PRIMARY KEY (id),
  FOREIGN KEY (owner_id) REFERENCES registered_user(id)
) ;


CREATE TABLE pledge (
  id int  NOT NULL,
  project_id int NOT NULL,
  backer_id int NOT NULL,
  pledge_amount int(10) NOT NULL,
  pledge_date datetime NULL DEFAULT current_timestamp, 
  backer_comments text NULL,
  PRIMARY KEY (id),
  FOREIGN KEY (backer_id) REFERENCES registered_user(id),
  FOREIGN KEY (project_id) REFERENCES project(id)
) ;

