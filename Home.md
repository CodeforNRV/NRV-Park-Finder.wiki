# Database Schema
The PostGIS database for this project can be accessed directly with the following connection info: 

* Host: database.codefornrv.org
* Database: blacksburg
* Schema: parks
* User: blacksburg_read
* Password: nrv

The following are the tables and brief description of the columns, though it is also self-documenting through in-database comments.

parks
-----
* **id** _integer_ NOT NULL, -- The internal ID of the park, as listed on the spreadsheet.
* **osm_info** _json_, -- JSON representation of the OpenStreetMap ID(s) and associate type used to identify the parks in OSM (and associate data from OSM). Example: 
```json
{
	"osm_info": [{
		"id": 123456,
		"type": "Way"
	}, {
		"id": 654321,
		"type": "Relation"
	}]
}
```
* **park_name** _text_, -- The official or most used name of the park.
* **alternate_names** _json_, -- A JSON representation (array) of alternative or other commonly used names for the park. For example, Blacksburg Municipal Park is sometimes referred to as Caboose Park. Example: 
```json
{
	"names": [{
		"name": "Caboose Park"
	}, {
		"name": "Other Park Name"
	}]
}
```
* **description** _text_, -- A description of the park.
* **address** _text_, -- The given address of the park, usually from an official website. Not all parks will have an official address.
* **url** _text_, -- The park's website.
* **steward_id** _integer_, -- The foreign key for the steward of the park, i.e. who is responsible for maintaining the park and who to contact with problems or questions.
* **point_location** _geometry(Point,4326)_, -- A point representing the park for faster lookups and placement than the polygons found in geometry.
* **geom** _geometry(MultiPolygon,4326)_ -- The PostGIS geometry of the park as imported from OpenStreetMap.

amenities
-----
* **id** _integer_ NOT NULL, -- The internal ID of the amenity.
* **osm_info** _json_, -- JSON representation of the OpenStreetMap ID(s) and associate type used to identify the amenities in OSM (and associate data from OSM). Example: 
```json
{
	"osm_info": [{
		"id": 123456,
		"type": "Way"
	}, {
		"id": 654321,
		"type": "Relation"
	}]
}
```
* **park_id** _integer_, -- The foreign key for the park in which the amenity is located
* **amenity_type_id** _integer_, -- The foreign key to the amenity_type table with the list of amenity types.
* **description** _text_, -- A description of the amenities.
* **geom** _geometry(MultiPolygon,4326)_ -- The PostGIS geometry of the amenities as imported from OpenStreetMap.

amenity_type
-----
* **id** _integer_ NOT NULL, -- The internal ID of the amenity type.
* **amenity_name** _text_, -- The name of the amenity, e.g. Tennis Courts, Shelter, or Swimming Pool
* **description** _text_, -- A description of the amenity if necessary.

stewards
-----
* **id** _integer_ NOT NULL, -- The internal ID of the steward.
* **steward_name** _text_, -- The name of the steward, i.e. who is responsible for a park.
* **url** _text_, -- The website of the park steward.
* **phone** _character varying(20)_, -- The main phone number of the steward.
* **address** _character varying(200)_, -- The mailing address of the park steward.
* **email** _character varying(200)_, -- The email address of the park steward.