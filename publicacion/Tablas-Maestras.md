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
          "name": "Intermediate"
      },
      {
          "id": 3,
          "name": "End"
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
          "id": 3,
          "name": "Infrastructure"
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
      }
  ]
  ```