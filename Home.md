<strong>File Naming Convention</strong><br>
* cf_* - AWS CloudFormation<br>
* tf_* - Terraform<br>
<br>
<strong>cloudformation</strong><br>
* cf_vpc-2subnets.yml - Creates a VPC, 2 subnets in different AZs, Internet Gateway and Route needed to get to the Internet.<br>
PREREQUISITES: Delete default VPC and route. Deleting existing subnets is not necessary, but advisable if you want to create your entire environment via cloudformation.<br>
<br>
