Sites to test:
* wordpress: http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/
* phalcon: http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/

1. Install tools: **yum install httpd-tools -y** and **yum install gnuplot -y**
2.  execute the test to phalcon site:
  * ab -n 100 -c 10 -g phanlcon-1-user-id.data http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/
3.  execute the test to wordpress site:
  * ab -n 100 -c 10 -g wordpress-1-user-id.data http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/
4.  execute the second test to phalcon site:
  * ab -n 200 -c 20 -g phanlcon-2-user-id.data http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/
5.  execute the second test to wordpress site:
  * ab -n 200 -c 20 -g wordpress-2-user-id.data http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/

