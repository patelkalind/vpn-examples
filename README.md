<p align="center">
<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/223f4838-a178-44cc-948c-5e0af92b9bf1"/>
</p>

<h1>VPN - Examples of Webpages between Various IP Addresses</h1>
In this exercise, we now observe the various webpages from the virtual machine, host computer, and VPN. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machine)
- Remote Desktop
- Virtual Private Network

<h2>Operating Systems Used </h2>

- Windows 10

<h2>Recap</h2>

In the VPN Setup and Usage page, we explained how to set up a virtual machine and a VPN and noted the IP addresses of the host computer, virtual machine, and VPN. Now we observe the various websites to see how they appear based on the IP address.



<h2>Observations</h2>

**Host Computer (United States)**

•	Domino’s (www.dominos.com) 
 
•	Pizza Hut (www.pizzahut.com) 
 
•	Disney (www.disney.com) 
 
•	Subway (www.subway.com) 
 
•	Taco Bell (www.tacobell.com) 
 
 
 
 
 
**Virtual Machine (India)**

•	Domino’s (www.dominos.co.in) 
 
•	Pizza Hut (www.pizzahut.co.in)
 
 
•	Disney (www.disney.in) 
 
•	Subway (www.subway.in) 
 
 
•	Taco Bell (www.tacobell.co.in)

NOTE: Type the exact website name shown above; typing “www.tacobell.com” will not redirect you to the Indian counterpart and will instead direct you to the US website.
 
 
 
 
**VPN within Virtual Machine (Netherlands)**

•	Domino’s (www.dominos.nl) 
Before Translation
 
After Translation
 

•	Pizza Hut (https://www.pizzahut.be/nl) 
Before Translation
 
After Translation
  

•	Disney (www.disney.nl) 
Before Translation
 
 
After Translation
 
 

•	Subway (https://www.subway.com/nl-nl/menunutrition) 
Before Translation
 
 
After Translation
 
 

•	Taco Bell (https://tacobell.nl/en/)
NOTE: Unlike most websites, Taco Bell Netherlands automatically translates to English upon visiting the domain
 
 

**Observations and Notes:**

- Most websites will redirect you to the host country’s IP where you want to seek (with the exception of Taco Bell, as the Indian website is a unique domain)
- Domino’s and Pizza Hut will display pepperoni pizza in their advertising for the US and Netherlands websites, but it is noticeably absent on the Indian site. This is likely due to corporations wanting to be sensitive to the cultures where they do business
- When the Dutch version of Disney’s website was translated to English on Microsoft Edge in the VM via VPN, it automatically assumed it to be Australian English.
-- Also noticeable in the Dutch version of Disney’s website is that the name for Moana 2 is different, as it’s called Vaiana 2. This is likely due to the cultural sensitivities as described previously.
- What is noticeable on Disney India’s website is a lack of advertising for Disney+, unlike the US and Netherlands websites. This is because Disney+ is part of JioHotstar in India.
- Interesting to note: in the Netherlands’ version of Taco Bell, they advertise Ben & Jerry’s ice cream as a dessert option on their menu. Ben & Jerry’s isn’t an option on the dessert menu of either the US or Indian Taco Bell



<br />
