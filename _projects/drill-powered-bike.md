---
layout: page
title: Drill-Powered Vehicle
description: An endurance-racing vehicle powered by a hand drill
img: assets/img/drill1.png
importance: 2
category: Design
giscus_comments: false
---

### Scope:

For Component Design (MCEN 3025), we put our learning to use in a drill-powered vehicle competition, where teams of 6 spend all semester doing everything from initial CAD designs all the way the machining and assembly of our vehicles. The class ends with an endurance competition, where teams compete to see how many laps of an 1100 foot course they can complete in 30 minutes.

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/drill1.png" title="Our Final CAD Model" class="img-fluid rounded z-depth-1" width="400px" %}
    </div>
</div>

### Requirements:

1. The vehicle HAD TO remain below 50 lbs
2. the vehicle HAD TO remain shorter than 7 feet
3. the vehicle HAD TO have at least 3 load bearing wheels (>20% of vehicle weight in each)

### Design Considerations:

We used a weighted design matrix to find the best combination of the following categories. The order they are listed in was our ranking of importance.
1. Minimizing weight
2. Maximizing wheel torque
3. Driver comfort
4. Minimizing cost
5. Widening wheelbase (to ensure we didn't flip on turns)
6. Minimizing rake angle

### My Contributions:

1. I was selected for the role of lead CAD engineer. I used weldment profiles within SOLIDWORKS to build our frame design, as well as vehicle-specific components such as a custom sprocket adapter and our drill-actuation setup. From there, I used COTS models from McMaster-Carr to create a full assembly of our entire vehicle, ensuring it met all design requirements. Finally, I created a full drawing package of every frame member, machined part, and our full assembly using GD&T to ensure correct machining. This also included a BOM that was used to ensure that the cost of the design stayed below our threshold.

2. After our successful design review and subsequent revisions, we moved to the machine shop to start manufacturing. My responsibilites included welding of the steel frame using MIG welding, cutting and coping of the tubes using mills and lathes, and assembly of COTS parts.

3. As we finished our vehicle assembly, I was a large part in the testing process before our competition. We were the first team with a completed bike out of all 37 entries, so we had two full weeks to test and optimize our design. We did multiple simulations of a full race, as well as testing of our drill to find optimal pit stop strategies.

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/drill5.png" title="Fixturing for Welding" class="img-fluid rounded z-depth-1" width="400px" %}
    </div>
</div>

### Our Competition Results:

Following our testing data, we had a good idea about how our vehicle would stack up against our competitors. Around 8 minutes into our 30 minute run we were on pace for a podium finish. Halfway through a lap, however, our bike lost all power to the wheels. After a sprint to the vehicle from the pits we walked it off the track and began our diagnosis.

I first dissasembled the rear hub assembly. We had reused an old kids bike wheel, so my first idea was that the interior threads of the coaster hub had stripped. However, upon finding everything inside intact, I turned my attention to the rear sprocket. That's when I found that our rear sprocket completely sheared it's spline connection to our wheel hub.

Unfortuantely, this led us to a DNF in the endurance part of the competition. We walked our vehicle up to the shop, and assembled a quick fix of zipties between the holes in the sprocket and the spokes of the wheel. This allowed us to participate in the drag race finale of the competition, and gain a few extra credit points for our resiliance during a critical failure.

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/drill4png.png" title="The Failed Rear Hub" class="img-fluid rounded z-depth-1" width="400px" %}
    </div>
</div>

### What I Learned:

Overall, I took a lot out of this experience.

1. Always check components that you don't have design control over. The gear design to transmit torque to the wheel was completely out of my hands, so I assumed there was nothing I had to analyze before design reviews. After this critical failure, I learned the hard way that even COTS parts that don't ever see a CAD edit still need design revisions.

2. Understand the limits of your design. I assumed that such a short race meant that there was essentially no fatigue strength analysis needed. However, over our two weeks of testing we performed close to 3 hours of driving, not 30 minutes. Because of this, the failure that DQ'ed us affected very few other teams, as most hadn't done enough testing to approach this fatigue strength.

3. Trust your team! At the start of the project, I communicated with the Project Manager that I could do a large majority of the CAD. This meant that I essentially dug a hole for myself, and when work started piling up the rest of the team couldn't do much to help me. Eventually I re-communicated with the PM explaining the situation. He was extremely understanding and delegated some of the CAD tasks to other members of the team, giving them ownership over individual part design and allowing me to work on the system as a whole.
