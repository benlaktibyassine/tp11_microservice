H2 DATABASE
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/12a86771-19da-4c4f-a68e-7e4ba3ea402a" />
Racine de l’API
curl -X GET 'http://localhost:8082/api'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/305e2c19-2043-4b19-a838-26b6278cc121" />
Tous les comptes
curl -X GET 'http://localhost:8082/api/comptes'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/28fd9d92-c45f-4ae1-837c-f12e5c6f88b0" />
Comptes de type EPARGNE
curl -X GET 'http://localhost:8082/api/comptes/search/byType?t=EPARGNE'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eb4f0c28-a19b-4240-9d07-0db9e68471b5" />
Projection "solde"
curl -X GET 'http://localhost:8082/api/comptes?projection=solde'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/abe749c8-57ab-40c6-a708-4bd5b698a626" />
Projection "mobile"
curl -X GET 'http://localhost:8082/api/comptes?projection=mobile'
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/72ba8707-78d7-4e90-9caf-e6c18ab4230c" />
