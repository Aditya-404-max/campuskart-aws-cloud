# campuskart-aws-cloud
CampusKart - new website page for the AWS project

Files
- user-data-v2.txt    : paste this in EC2 > Actions > Instance settings > Edit user data (instance must be Stopped)
- logo.png            : new logo - upload to your S3 bucket (replace the old logo.png)
- index-preview.html  : open on your computer to preview the design (no AWS needed)

Order
1. Upload logo.png to S3 bucket campuskart-assets-aditya2026 (overwrite old one)
2. Server 1: Stop -> Edit user data -> paste user-data-v2.txt -> Start
3. Wait until target is Healthy, then do the same for Server 2
4. Open the load balancer link (http://campuskart-alb-1375123006.ap-south-1.elb.amazonaws.com/) and refresh: new design + Instance ID changes
