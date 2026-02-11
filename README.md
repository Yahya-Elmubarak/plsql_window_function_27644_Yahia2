# plsql_window_function_27644_Yahia2
**Business Context**

Move Rwanda is a transportation and delivery company operating in Rwanda. The company provides ride and delivery services through a mobile application.

**Data Challenge**

The company collects large amounts of data about customers, drivers, trips, and revenue. However, management finds it difficult to analyze customer behavior, regional performance, and monthly revenue trends.

**Expected Outcome**

The analysis will help management improve service quality, increase revenue, and make better business decisions based on data insights

**Success Criteria (Five Measurable Goals)**
Goal	Window Function
Identify top 5 customers by revenue	RANK()
Calculate running monthly revenue	SUM() OVER()
Analyze month-to-month growth	LAG()
Segment customers into quartiles	NTILE(4)
Compute 3-month moving average	AVG() OVER()

**Database Schema Design**
 <img width="1536" height="1024" alt="ChatGPT Image Feb 11, 2026, 11_00_37 PM" src="https://github.com/user-attachments/assets/9f002067-2dd7-4084-80a5-e7e0f6640ad8" />

**Part A: SQL JOINs**
INNER JOIN
<img width="712" height="704" alt="Screenshot 2026-02-11 223927" src="https://github.com/user-attachments/assets/e1b18b0e-048a-4f0d-95cc-3c7d62615103" />

LEFT JOIN
<img width="717" height="655" alt="Screenshot 2026-02-11 224117" src="https://github.com/user-attachments/assets/f202970e-de69-4dbc-9cd9-547738d0add6" />

RIGHT JOIN
<img width="726" height="663" alt="Screenshot 2026-02-11 224131" src="https://github.com/user-attachments/assets/13ca0e22-1346-40f8-8358-82989b6010c7" />

FULL OUTER JOIN
<img width="715" height="707" alt="Screenshot 2026-02-11 224145" src="https://github.com/user-attachments/assets/240aea8d-9e68-4370-b8a8-4c36f434565b" />

SELF JOIN
<img width="720" height="685" alt="Screenshot 2026-02-11 224303" src="https://github.com/user-attachments/assets/ad41f488-94df-4d9d-a573-8de8c7ba8fc6" />

**Part B: SQL Window Functions**
Ranking Functions
<img width="933" height="676" alt="Screenshot 2026-02-11 224910" src="https://github.com/user-attachments/assets/66994252-d16c-4d0f-bce2-74fe3f2de568" />


Aggregate Window Functions
<img width="931" height="692" alt="Screenshot 2026-02-11 224924" src="https://github.com/user-attachments/assets/9f1eb089-142d-4777-aef4-e40b3837ea2a" />

Navigation Functions (LAG)
<img width="920" height="691" alt="Screenshot 2026-02-11 224942" src="https://github.com/user-attachments/assets/7a3b0045-8819-48fa-9059-e60b79d0228e" />

Distribution Functions (NTILE)
<img width="928" height="671" alt="Screenshot 2026-02-11 224954" src="https://github.com/user-attachments/assets/a9c598d4-dfc1-4f12-9fdb-c13ef1cdd0c7" />
**GitHub Repository**
 **Move Rwanda Data Analysis**

**Business Problem**
Analyze customer and trip data to improve company performance.

**Database Schema**
Three main tables: Customers, Drivers, Trips.

 **JOIN Queries**
Includes INNER, LEFT, RIGHT, FULL, and SELF JOIN.

 **Window Functions**
Ranking, Aggregate, Navigation, Distribution functions.

**Key Insights**
- Top customers generate most revenue.
- Some drivers are inactive.
- Revenue increases in peak months.

**Integrity Statement**
All work is original and properly cited.


**Results Analysis**
**Descriptive**

Revenue increased during holidays.

**Diagnostic**

Increase happened because of higher customer demand.

**Prescriptive**

Offer discounts in low seasons to increase trips  

**References**
Move by Volkswagen Rwanda official website – description of Move’s services and mobility solutions (ride-hailing, fleet solutions).
https://move.rw/

Move services details (Move Share & Move Ride) – official explanation of the transportation solutions offered on the Move platform.
https://move.rw/views/home/home.html

Information on Move Ride in Kigali – overview of how the ride-hail service works across Kigali and what features it provides.
https://asea.smartevent.rw/travel.html

History of Move launch in Rwanda – reporting on when the vehicle service was introduced as a new mobility solution in Kigali.
https://www.ktpres


