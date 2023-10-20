```

Year: The year when the flight took place.
Month: The month when the flight took place.
DayofMonth: The day of the month when the flight took place.
DayOfWeek: The day of the week when the flight took place (e.g., Monday, Tuesday, etc.).
DepTime: The actual departure time of the flight.
CRSDepTime: The scheduled departure time of the flight.
ArrTime: The actual arrival time of the flight.
CRSArrTime: The scheduled arrival time of the flight.
UniqueCarrier: A code or identifier for the airline operating the flight.
FlightNum: The flight number of the specific flight.
TailNum: The aircraft tail number, which uniquely identifies the aircraft.
ActualElapsedTime: The actual time taken for the flight, including departure and arrival times.
CRSElapsedTime: The scheduled (planned) time for the flight, including departure and arrival times.
AirTime: The amount of time the aircraft was in the air during the flight.
ArrDelay: The actual arrival delay in minutes.
DepDelay: The actual departure delay in minutes.




Origin: The code or identifier for the airport of origin.
Dest: The code or identifier for the destination airport.
Distance: The distance in miles between the origin and destination airports.
TaxiIn(활주로): The time in minutes that the aircraft spent taxiing after landing.
TaxiOut: The time in minutes that the aircraft spent taxiing before taking off.
Cancelled: A binary indicator (0 or 1) to show if the flight was canceled.
CancellationCode: A code representing the reason for flight cancellation (e.g., weather-related, carrier-related).
Diverted: A binary indicator (0 or 1) to show if the flight was diverted to an alternate airport.
CarrierDelay: The delay attributed to the airline carrier, in minutes.
WeatherDelay: The delay attributed to weather conditions, in minutes.
NASDelay: The delay attributed to National Airspace System (NAS) issues, in minutes.
SecurityDelay: The delay attributed to security-related issues, in minutes.
LateAircraftDelay: The delay attributed to a previously delayed aircraft, in minutes.

```

```
EDA 

예상 서비스
1. 항공 정보 입력 시 도착 시간 예측

2. 항공 티켓 구매 시 알 수 있는 정보들을 입력받아, 해당 비행 예상 시간 및 지연율 / 취소 확률 예측


데이터 양이 많긴 하지만, NA 값이 많아서 ML에 쓰이려면 전처리가 필요할 것 같음



```