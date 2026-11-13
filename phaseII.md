# Phase II: Refining interaction and designing wireframes

## Introduction

Campus Cuisines is an application designed to address the lack of transparency between residents and the university dining hall. Although menus and hours are available online, there is no system for students to review meals, and it can be difficult to find key information, such as which dishes are safe for individuals with food allergies, without actually going inside the dining hall. Campus Cuisines brings all of this information together in one place so residents know what to expect from the dining hall and its various stations. This phase of the project focused on implementing functionality such as filters and account creation, and on developing the UI. Filters are used to exclude dishes with specific ingredients. We chose which features should have their own dedicated pages and which should be pop-ups. On the UI side, we created wireframes to get an idea of how our application should look and flow, and then conducted a cognitive walkthrough on them.

## Methods

In this phase, we utilized a two-question Cognitive Walkthrough as the main research method. The current set of wireframes, along with the two scenarios developed in Phase 1, was posted for other UX Student Evaluators to analyze. Two separate UX Student Evaluators (n=2) engaged with our scenarios, one each. Based on the wireframes available at the time of the walkthrough, both evaluators walked through the wireframes from the perspective of their selected persona.

For the first persona, the evaluator attempted to find gluten-free dishes due to an allergy. For the second, the evaluator simulated trying to find the most enticing dish. The evaluators recorded the steps they made, basing each step on two specific questions: Will the user know what to do at this step? If the user makes the right decision, will they know that they made the correct decision? The evaluators submitted their list of steps with answers to both of these questions to our team for review.

We have also collected informal feedback based on the demo of the application developed by the Software Engineering team. There were 2 rounds of demo for various stages of app completion. The feedback was gathered from the classroom of undergraduate software engineering students (n=10+) after the app was presented to them. The feedback topic for both rounds was: What additional features would you like to see in CampusCuisines.

## Findings

The cognitive walkthrough resulted in informing and showing the CampusCuisine UX team that the main features of the app are in place, but users have difficulty navigating between pages to reach them. 

The first evaluator, using John's scenario, couldn't find the gluten free dishes. With this, the homepage itself wasn't clearly marked, there were no visible filter options, and the function and purpose of the search bar was unclear. Even though the wireframes included a "Dishes" page with allergen filters, the evaluator really had no way of knowing how to navigate to it, and creating an account wasn't any help. 

The second evaluator, using Ben's scenario, found reviews simple to view and see from the main page. However, they couldn't really tell where each button led and navigated to, and had to scroll to find detailed reviews. After choosing a meal, the evaluator couldn't find the location of the station, since the app provided no information about it. 

In both of the walkthroughs, the evaluators were usually able to figure out what to do but could barely and rarely confirm that they were making advancements toward their objective. The feedback from the Software Engineering team's demo also recommended and suggested several features that can further guide future design decision and implementations. Some of the notable suggestions mentioned offering support for other dining locations as well as having a review history.

## Conclusions

Based on the cognitive walkthroughs, we found that users value clearly marked homepage and a navigation bar with a steady and consistent links to Dishes, Stations, and Reviews on every page. John's walkthrough showed that a feature is only useful if users are able to find it, so dietary filters should be accessible from the homepage and search results. Additionally, the search bar should also state what it searches for. As for Ben's walkthrough, it showed that finding the dining location is very important, just like reading reviews, so each station should include information about location. Reviews on the homepage should also connect and link directly to full reviews and station pages. Reviews were already easy to see, and Google sign in was straightforward, so both should stay. These changes and implementations will help users navigate through Campus Cuisines with ease and result in more usage of key features such as filters and reviews. 

Based on the informal feedback, we decided to integrate the review history into the account page based on one of the suggestions. We also decided to postpone the suggested features that rely on the support for multiple dinging locations. Those features are not a part of our MVP so we decided that due to the time constrains, their design and implementation was not feasible.

## Caveats

Some caveats our UX team recognizes are that: the research method, Cognitive Walkthrough, was not performed by professionals, but by other UX students who may have limited relevant experience. Additionally, the Cognitive Walkthrough was done on an incomplete set of wireframes. If all wireframes were present in their final form, the results of the walkthrough would have been more insightful and reflective of the actual state of the design. Another caveat inherent to the research method is that the Cognitive Walkthrough evaluates how easy is a system is to learn for new or infrequent users. Therefore, the results we got are most applicable for improving learnability and not necessarily other aspects of UX. For the informal feedback, the state of the app was incomplete similarly to wireframes.

