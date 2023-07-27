Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Start"
      },
      {
          "id": 2,
          "name": "End"
      },
      {
          "id": 3,
          "name": "Intermediate"
      },
      {
          "id": 4,
          "name": "Unique"
      }
  ]
  ```

#### Tipos de Dispositivo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Baliza"
      },
      {
          "id": 2,
          "name": "Chaleco"
      },
      {
          "id": 3,
          "name": "Cono"
      }
  ]
  ```

#### Tipos de Uso del Dispositivo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceUseTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Worker"
      },
      {
          "id": 2,
          "name": "Vehicle"
      },
      {
          "id": 3,
          "name": "Infrastructure"
      }
  ]
  ```

#### Tipos de Vehículo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**vehicleTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 0,
          "name": "None"
      },
      {
          "id": 1,
          "name": "Car"
      },
      {
          "id": 2,
          "name": "Motorbike"
      }
  ]
  ```
#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Encendido"
      },
      {
          "id": 2,
          "name": "Activado"
      },
      {
          "id": 3,
          "name": "Apagado"
      },
      {
          "id": 4,
          "name": "Apagado Forzado"
      }
  ]
  ```