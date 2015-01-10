## Data Models
- [Node](../wiki/Data%20Models#node)
- [Sensor](../wiki/Data%20Models#sensor)
- [Measurement](../wiki/Data%20Models#measurement)

***

### Node
A node is a collection of hardware modules, such as sensors, actuators, communications modules, energy harvesting components, batteries etc.

A node has the following attributes:

```
- guid          # globally unique identifier
- label         # A qualified name given to the node, eg Node 1234 (at junction of CIty Hall)
- lat           # GPS latitude of deployment location
- lng           # GPS longitude of deployment location
- description   # Meta-data for the node, such as firmware version and other qualified information
```

### Sensor
A sensor is a module that takes measurements of physical phenomena - environmental parameters such as light intensity, temperature, humidity, gas and dust particle levels, human proximity - and stores them into a digital representation.

A sensor has the following attributes:

```
- sensing_interval    # time between sensor measurements, measured in milliseconds
- modality            # illuminance, temperature, humidity, gas_CO2, dust_PM10, pir_proximity
- unit                # lux, degC, %, ppm, mmol
- range_max           # upper limit of its measurement, e.g. 65000 lux for illuminance sensor
- range_min           # lower limit limit of its measurement, e.g. 10 lux for illuminance sensor
```

In some cases, a physical sensor may be able to sense multiple modalities, e.g. a 9-axis IMU. In this instance, one sensor instance is constructed for each modality: `accel3, gyro3, magneto3`.

### Measurement
A measurement is a set of values describing a physical phenomenon at a particular point-in-time by a specific sensor. It can take the form of a single value (e.g. temperature) or an array of values (3-axis accelerometer), and it may or may not be calibrated.

A measurement has the following attributes:
```
- type              # string representation of the measurement modality inherited from its sensor source
- sensor_id         # private identifier of the associated sensor source (database internal)
- node_id           # private identifier of the associated node (database internal)
- node_guid         # public globally unique identifier of the associated node
- recorded_at       # UNIX timestamp when data was sampled
- sequence_number   # auto-incremented value unique to each node
- calibrated        # boolean value indicating whether the data is raw or calibrated
- data              # JSON-serialized string of measured key-value attribute pairs
```

In our data model design, a sensor measurement's data is stored as a dictionary of key-value pairs and serialized as JSON. This is because a measurement may have multiple attributes or dimensions. For example, a NoiseMeasurement may have values in various frequency bins, and a Accel3Measurement may contain an array of 3 quantities. Instead of constructing a database column for every possible attribute or dimension, we serialize each measurement's data tuple into a JSON string representation.

This follows the [Single Table Inheritance (STI)](http://www.martinfowler.com/eaaCatalog/singleTableInheritance.html) design pattern, using a single database table to store measurements of various modalities and attribute types, for (i) quick querying and indexing, and (ii) flexibility to store measurements from many kinds of sensor modalities, without constructing a dedicated database table each time.

**NOTE:** This concept is similar to document-store NoSQL databases, such a MongoDB, which simply stores data as JSON, and we did consider this approach in the data model design. However, due to the nature of data model associations - i.e. a node has many sensors and a sensor has many measurements - we feel that a relational model may be simpler to begin with.