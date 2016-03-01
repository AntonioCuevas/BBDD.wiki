# COMANDOS SQL

CREATE DATABASE TALLER2; **_//crear una base de datos_**

CREATE TABLE MECANICOS
(NOMBRE CHAR(25), APELLIDO CHAR(25), DNI CHAR(10), FECHA_NACIMIENTO DATE, TITULACION CHAR(50)); **//crear tabla y agregar campos cuando creas una tabla**

ALTER TABLE `COCHE` ADD `KILOMETROS` INT( 6 ) NOT NULL ; **//agregar un campo a una BBDD ya creada**

ALTER TABLE `COCHE` ADD PRIMARY KEY ( `MATRICULA` ) ; **//agregar clave principal a un campo ya creado**

ALTER TABLE `ORDEN_REPARACION` DROP `COD_REPARACION` ; **//borrar campo en una BBDD**

ALTER TABLE `ORDEN_REPARACION` ADD INDEX ( `DNI` ) ; **//asignar un campo index**

INSERT INTO `TALLER`.`MECANICOS` (`DNI` ,`NOMBRE` ,`APELLIDO` ,`TITULACION` ,`FECHA_NACIMIENTO`)
VALUES ('444444444D', 'Alex', 'Garcia', 'FP superior mecanica', '1965-5-7'); **//insertar registros a una tabla**

SELECT `DNI` , `MATRICULA`FROM `ORDEN_REPARACION`WHERE `DNI` = '222222222B'LIMIT 0 , 30 **//Seleccionar 




SELECT ORDEN_REPARACION.MATRICULA, MECANICOS.NOMBRE, COCHE.MARCA_COCHE, ORDEN_REPARACION.DNI
FROM COCHE, MECANICOS, ORDEN_REPARACION
WHERE ORDEN_REPARACION.DNI = MECANICOS.DNI
AND ORDEN_REPARACION.DNI = '222222222B'
LIMIT 0 , 30




INSERT INTO jugadores_historico SELECT * FROM Jugador WHERE YEAR(Fecha_alta) < YEAR(current_date()) **//Insertar datos de una tabla a otra**



SELECT AVG(column_name) FROM table_name **//sacar media**