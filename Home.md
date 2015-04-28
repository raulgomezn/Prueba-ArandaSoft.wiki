# Welcome to the Prueba-ArandaSoft wiki!
Prueba técnica.

# Modelo E-R
![modelo](http://sim1.subirimagenes.net/img/2015/04/28/150428124333475514.png)


# Script DB
/*==============================================================*/
/* Database name:  DBARANDA                                     */
/* DBMS name:      Microsoft SQL Server 2008                    */
/* Created on:     27/04/2015 9:38:27 p. m.                     */
/*==============================================================*/


drop database DBARANDA
go

/*==============================================================*/
/* Database: DBARANDA                                           */
/*==============================================================*/
create database DBARANDA
go

use DBARANDA
go

/*==============================================================*/
/* Table: PERMISO                                               */
/*==============================================================*/
create table PERMISO (
   IDPERMISO            int                  identity,
   IDROL                int                  null,
   NOMBRE               varchar(50)          not null,
   HABILITADO           bit            not null,
   constraint PK_PERMISO primary key nonclustered (IDPERMISO)
)
go

/*==============================================================*/
/* Index: ROL_PERMISO_FK                                        */
/*==============================================================*/
create index ROL_PERMISO_FK on PERMISO (
IDROL ASC
)
go

/*==============================================================*/
/* Table: ROL                                                   */
/*==============================================================*/
create table ROL (
   IDROL                int                  identity,
   IDUSUARIO            int                  null,
   NOMBRE               varchar(50)          not null,
   constraint PK_ROL primary key nonclustered (IDROL)
)
go

/*==============================================================*/
/* Table: USUARIO                                               */
/*==============================================================*/
create table USUARIO (
   IDUSUARIO            int                  identity,
   NOMBRE               varchar(50)          not null,
   DIRECCION            varchar(50)          not null,
   TELEFONO             varchar(50)          not null,
   EMAIL                varchar(50)          not null,
   constraint PK_USUARIO primary key nonclustered (IDUSUARIO)
)
go

alter table PERMISO
   add constraint FK_PERMISO_ROL_PERMI_ROL foreign key (IDROL)
      references ROL (IDROL)
go

alter table ROL
   add constraint FK_ROL_ROL_USUAR_USUARIO foreign key (IDUSUARIO)
      references USUARIO (IDUSUARIO)
go
# INSERTS
INSERT INTO Usuario (Nombre, Direccion, Telefono, Email) VALUES ('Raul', 'Calle 13', '12345', 'raul@hotmail.com');
INSERT INTO Usuario (Nombre, Direccion, Telefono, Email) VALUES ('Leidy', 'Cra 15', '154545', 'raul.gomezn@hotmail.com');
INSERT INTO Usuario (Nombre, Direccion, Telefono, Email) VALUES ('Katherine', 'Calle 106', '2313551', 'raul.gomezn@gmail.com');
INSERT INTO Usuario (Nombre, Direccion, Telefono, Email) VALUES ('Julian', 'Cra 1', '97851', 'raul.gomezn@mail.com');

INSERT INTO ROL (idUsuario, Nombre) VALUES (1,'Visitante');
INSERT INTO Rol (idUsuario, Nombre) VALUES (2,'Usuario autenticado');
INSERT INTO Rol (idUsuario, Nombre) VALUES (3,'Editor');
INSERT INTO Rol (idUsuario, Nombre) VALUES (4,'Administrador');

INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Leer', 1, 1);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Buscar', 1, 1);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Leer', 1, 2);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Buscar', 1, 2);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Comentar', 1, 2);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Leer', 1, 3);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Buscar', 1, 3);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Aprobar', 1, 3);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Leer', 1, 4);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Buscar', 1, 4);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Borrar Comentario', 1, 4);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Crear usuario', 1, 4);
INSERT INTO Permiso (Nombre, Habilitado, IdRol) VALUES ('Eliminar usuario', 1, 4);


