## Documentación Endpoints

### Usuario

|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**login**|Iniciar sesión|POST|/user/login|<p>- Email: String</p><p>- Password: String</p>|
|**register**|Registrarse|POST|/user/register|<p>- Email: String</p><p>- Password: String</p><p>- Name: String</p><p>- LastName: String</p>|
|<p>**Notify** </p><p>**admin**</p>|Notificar administardor |POST|/admin/notify|<p>- Message: String</p><p>- Subject: String</p>|
|**View booking list**|Revisar reservas|GET|/admin/bookings||
|**logout**|Cerrar sesión|POST|/user/logout||


### HotelPlanBooking


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Book Hotel Plan**|Reservar plan de hotel|POST|/HotelPlanBooking|<p>- InitDate: String</p><p>- EndDate: String</p><p>- HotelPlan: </p><p>- ID: int</p><p>- Price: double</p><p>- Description: String</p><p>- PeopleNumber: Int</p>|
|**Get hotel plans**|Consultar reservas|GET|/HotelPlanBooking/{user Id}||
|**Cancel hotel plan**|Cancelar reserva|DELETE|/HotelPlanBooking/{id}||

###  TourBooking


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Book tour**|Reservar tour|POST|/TourBooking|<p>- InitDate: String</p><p>- EndDate: String</p><p>- Tour: </p><p>- ID: int</p><p>- name: double</p><p>- bookings: String</p><p>- price: Int</p>|
|**Get tour bookings**|Consultar reservas|GET|/TourBooking/{userId}||
|<p>**Cancel tour** </p><p>**booking**</p>|Cancelar reserva|DELETE|/TourBooking/{id}||

### Tour


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Consultar Tour**|Consultar Tour por características|GET|/Tour/ {Fecha}?{Nombre}?{Precio}?{Ciudad}?{Cantidad de Personas}||
|**Obtener Tour por ID**|Comparar Toures, Detallar Tour|Get|/Tour/{id}||

### City


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Crear Ciudad**|Gestionar Ciudades|POST|/admin/City|<p>- Nombre Ciudad: String</p><p>- Nombre País: String</p>|
|**Obtener Ciudades**|Gestionar Ciudades|GET|/admin/City||
|**Obtener Ciudad por ID**|Gestionar Ciudades|GET|/admin/Ciudad/{id}||
|**Actualizar Ciudad**|Gestionar Ciudades|PUT|/admin/Ciudad|<p>- ID Ciudad: Integer</p><p>- Nombre Ciudad: String</p><p>- Nombre País: String</p>|
|**Eliminar Ciudad**|Gestionar Ciudades|DELETE|/admin/Ciudad/{id}||

### TourSpot


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**CreateTourSpot**|Gestionar Sitios turísticos – Gestionar Ciudades|POST|/admin/TourSpot||
|**DeleteTourSpot**|Gestionar Sitios turísticos – Gestionar Ciudades|Delete|/admin/TourSpot||
|**UpdateTourSpot**|Gestionar Sitios turísticos – Gestionar Ciudades|PUT|/admin/TourSpot||

### Hotel


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Create Hotel**|Gestionar Hoteles|POST|/Hotel|<p>- Nombre Hotel: String</p><p>- Estrellas: Double</p><p>- Dirección: String</p><p>- Photos: URL</p>|
|**Get Hotels**|Gestionar Hoteles|GET|/Hotel||
|**Get Hotel by por ID**|Gestionar Hoteles|GET|/Hotel/{id}||
|**Update Hotel**|Gestionar Hoteles|PUT|/Hotel|<p>- ID del Hotel: Integer</p><p>- Nombre Hotel: String</p><p>- Estrellas: Double</p><p>- Dirección: String</p><p>- Photos: URL</p>|
|**Delete Hotel**|Gestionar Hotel|DELETE|/Hotel/{id}||

### HotelPlan


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Create Plan de Hotel**|Gestionar Plan Hoteles|POST|/admin/HotePlan|<p>- Nombre Hotel: String</p><p>- Fecha de Inicio: String</p><p>- Fecha de Fin: String</p><p>- Número de personas: Integer</p>|
|**Get Hotel Plans**|Gestionar Plan de Hotel|GET|/HotelPlan||
|**Get Hotel Plans by Hotel ID**|Gestionar Plan de Hotel|GET|/HotelPlan/hotel/{idHotel}||
|**Get Hotel Plan by ID**|Gestionar Plan de Hotel|GET|/HotelPlan/{id}||
|**Update Hotel Plan**|Gestionar Plan Hoteles|PUT|/admin/HotelPlan|<p>- ID del Plan de Hotel: Integer</p><p>- Nombre Hotel: String</p><p>- Fecha de Inicio: String</p><p>- Fecha de Fin: String</p><p>- Número de personas: Integer</p>|
|**Delete Hotel Plan**|Gestionar Plan Hoteles|DELETE|/admin/HotelPlan/{id}||
|**Recommed Hotel Plan**|Recomendar planes de Hoteles|GET|/HotelPlan/recommend/{tourId}||

### Ticket


|**Nombre**|**CU relacionado**|**Verbo  HTTP**|**Ruta**|**Body**|
| :-: | :-: | :-: | :-: | :-: |
|**Get flight tickets**|Reservar plan de hotel|GET|/ticket/{airline}/{departure}/{destination}||