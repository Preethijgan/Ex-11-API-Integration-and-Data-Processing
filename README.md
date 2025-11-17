# Ex-11 API Integration and Data Processing

### Name: Preethi J
### Register Number: 212223220080

## Aim:
To Call a REST API (Ex. Weather API), process the JSON response, and write the data to a database.

## Procedure:
1. Get API Key from a weather provider (e.g., OpenWeatherMap).

2. Use Input Dialog to get the city name.

3. Create the API endpoint URL: Example: "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric"

4. Use the HTTP Request activity:

- Method: GET
- URL: The full endpoint above
- Set Output to a variable (e.g., responseWeather)

5. Use Deserialize JSON to parse responseWeather.

6. Extract values like:

- Temperature: jsonObject("main")("temp").ToString

- Description: jsonObject("weather")(0)("description").ToString

7.Display the result in a Message Box.

## Workflow:
<img width="1180" height="574" alt="Screenshot 2025-11-17 214456" src="https://github.com/user-attachments/assets/d9f65251-e25a-4753-b3fd-268466fbbdc0" />
<img width="1177" height="575" alt="Screenshot 2025-11-17 214512" src="https://github.com/user-attachments/assets/8723ef9b-ca32-4006-927a-98ae739bfaef" />
<img width="1171" height="578" alt="Screenshot 2025-11-17 214527" src="https://github.com/user-attachments/assets/fe7384b4-e9d7-462f-8271-9ff233d77def" />
<img width="1170" height="579" alt="Screenshot 2025-11-17 214539" src="https://github.com/user-attachments/assets/9a5ab995-bc1c-4be3-9fab-5d665b921c40" />
<img width="1165" height="572" alt="Screenshot 2025-11-17 214555" src="https://github.com/user-attachments/assets/ca4dfe86-53b8-4e6e-8a73-59a7fa15e9f7" />


## Output:
<img width="1171" height="580" alt="Screenshot 2025-11-17 214716" src="https://github.com/user-attachments/assets/29746de7-4762-424b-8b5c-924650715a38" />
<img width="1177" height="578" alt="Screenshot 2025-11-17 214729" src="https://github.com/user-attachments/assets/3dfe115c-683b-43e9-9647-20ecbcb5d9f2" />
<img width="1169" height="458" alt="Screenshot 2025-11-17 214738" src="https://github.com/user-attachments/assets/29524994-0b76-436c-8b1b-788cab766b5f" />


## Result:
Hence the Rest API is called, JSON response is processed and written to the database.

