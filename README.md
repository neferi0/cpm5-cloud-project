<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg" height="25%" width="35%"/>
</p>

<h1> Creating Secure Private Cloud Environment: Fifth Milestone </h1>
This is a walkthrough on how I created a Cloud Environment that was secured through a Virtual Private Cloud.<br/>


<h2> Software & Technologies Used</h2>

- Amazon Web Services (Virtual Machines/Cloud Platform)
  
<h2>Steps</h2>
<h3 align="center">Testing and Logging</h3>
<br />
<p>
<h3 align="center">In the final part of the milestone, I needed to test and ensure that the VPC worked with the EC2 instance and that it all the components were active. Firstly, I ensured that the rules and security group were in place by trying to connect to the game server, and if something was wrong, that meant that the rules were not configured correctly. I used an SSH connection to the Linux virtual machine that I created with the private key that was used for symmetric encryption to host a Minecraft server that entirely ran through the VPC. I was able to make a connection and was and access the video game server on my home machine, and I also made sure that the same was true for someone else who was outside of the local network to see if the security groups worked. Another person who was outside of the local network was able to join the server with the correct encryption key, ensuring that it was accessible to those I allowed access to, but secure to any malicious agents (See Figure 1). 
</p>
<p>
    <img src="https://i.imgur.com/8FSHC2F.png" height="65%" width="75%" />
</p>
<h3 align="center">Network ACLs and Tweaking and Optimizing</h3>
<br />
<p>
<h3 align="center">). With the new activity, I checked to make sure that the logs were being sent in from the different groups that had log stream, so I checked in both CloudWatch and in the VPC flow logs and found that both were properly logging all of the information (See Figure 2). The network ACLs were optimized because there was no drop off in regards of server performance and the EC2 instance volumes were exactly the same as any other game that had a relatively small multiplayer server, so it further optimized the performance of the server, leading to a powerful, efficient, and secure system.
<p>
<br />
   <img src="https://i.imgur.com/cRolAEs.png" height="65%" width="75%" />
</p>
<br />
<br />
<h3 align="center">Project Conclusion</h3>
<br />
<p>
<h3 align="center">). In total, this project furthered my knowledge in experience with cloud architecture. I had to create and configure VPC CIDR blocks, subnet configurations, route tables and gateways to ensure that the system would be able to properly access the internet and communicate with other networks and systems. I was able to make the VPC even more cost-efficient and effective through constantly updating the architectural design of the VPC, creating the final product which was fully optimized (See Figure 3). To create the EC2 instance itself, I gained hands-on experience with Linux operating systems since that’s what I ran the server on as well as with coding in Amazon VPC where I fully customized the previously stated. I went in and downloaded the server and created and edited files to customize the server to fit the needs of the VPC to ensure that it would run properly. I also learned the process of how AWS is able to make logs and send them out to the correct place, and how a minute error can render in a vulnerable system due to poor monitoring. 
<p>
<br />
   <img src="https://i.imgur.com/DfSYFOS.png" height="65%" width="75%" />
<br />
<br />
<h3 align="center">This concludes the final milestone </h3>
