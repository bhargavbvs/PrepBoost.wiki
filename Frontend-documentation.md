The frontend currently implements the Node. JS and React framework.

We have created the navigation bar with Home, Year-wise questions, Topic-wise questions currently.

# Login button
 By clicking on the Login button, login page will be opened and it will also have a button to redirect to signup page.

# Home button
 By clicking on the Home button, we go to the welcome page of PrepBoost.com.

# Year wise button 
By clicking on the year-wise button, different years from 2021 to 2011 in sorted order along with the respective images relevant to that specific year are displayed.  
## Images significance
The images we choose signify the most important question asked in that specific year of the exam. Further, it is chosen so that it motivates the students to learn more about it. 
On selecting a specific year, the users will be displayed all the questions data from that specific year. (yet to be implemented)

# Topic Wise button
In the topic wise button, topic wise/subject wise questions are displayed.
After analyzing the paper and speaking to some students who are preparing for the exam, we have categorized all the questions in the Prelims paper into 18 sub-categories like Economy, Polity, Geography, Ancient History, Modern History and more.
Students can also focus on the specific topic/subject which they need to improve/focus upon.
UI/UX design: We have selected the specific images that will be relevant for the specific subject so that the user can identify the subject/topic directly even without reading the text. This is done by keeping in mind the UI/UX design.

# Questions
When the user clicks on the year or topic he wants to prepare, the questions related will be fetched from the backend and displayed here. Users can answer these questions. The answers will be stored in the session. Once he answers all the questions in the section, scores and results will be displayed.



We created the user interface by using react-router-dom for the creation of buttons, navigation bar, cards.
In the main.go we have created template App.js for creation of navigation bar, styling, coloring, resizing.
In the component's template, we have defined buttons, cards, etc

# Different devices
We designed a responsive website that automatically adjusts different screen sizes and viewports to make it look good on all devices (desktops, tablets, and phones).
