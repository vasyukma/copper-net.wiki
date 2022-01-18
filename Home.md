Welcome to the copper-net wiki!
-- DROP TABLE IF EXISTS unit;
DROP TABLE IF EXISTS node_children;
DROP TABLE IF EXISTS node;
DROP TABLE IF EXISTS node_type;

CREATE TABLE node_type
(
	id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
	long_name text NOT NULL,
	short_name text NOT NULL,
	description text NOT NULL	
);

INSERT INTO node_type
(long_name, short_name, description)
VALUES
('unit', 'UNIT', 'Подразделение'),
('territory', 'TR', 'Территория'),
('building', 'BD', 'Здание'),
('floor', 'FL', 'Этаж'),
('room', 'RM', 'Помещение'),
('cabinet', 'CB', 'Шкаф');

-- INSERT INTO storage_location_type
-- (storage_location_type_id, short_name, description)
-- VALUES
-- (1, 'UNIT', 'Подразделение'),
-- (2, 'TR', 'Территория'),
-- (3, 'BD', 'Здание'),
-- (4, 'FL', 'Этаж'),
-- (5, 'RM', 'Помещение'),
-- (6, 'CB', 'Шкаф');

-- CREATE TABLE node
-- (
-- 	id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
-- 	id int,
-- 	parent_storage_id int,
-- 	local_identity_name text NOT NULL,
-- 	description text
-- );

INSERT INTO node
(id, parent_id, type_id, short_name, long_name, description)
VALUES
(1, null, 1, 'CMK', 'ООО "СПК" (Филиал "Черепановский")', ''),
(2, 1, 2, 'CMK', 'Территория ЧМК', ''),
(3, 2, 3, 'MB', 'Главный корпус ЧМК', '');

INSERT INTO node
(id, parent_id, type_id, short_name, long_name, description)
VALUES
(5, null, 1, null, 'ООО "СПК" (Филиал "Черепановский")', '');

-- CREATE TABLE unit
-- (
-- 	unit_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
-- -- 	name text NOT NULL,
-- -- 	scs_name text NOT NULL,
-- 	storage_location_id int,
-- -- 	description text,
-- 	CONSTRAINT storage_location_id_fk
-- 		FOREIGN KEY (storage_location_id)
-- 		REFERENCES storage_location (storage_location_id)
-- );

-- INSERT INTO unit
-- (name, scs_name, storage_location_id, description)
-- VALUES
-- ('ЧМК', 'CMK', 1, 'Территория ЧМЗК'),
-- ('Главный корпус', 'MB', 2, 'Главный корпус');