Sites to test:
* wordpress: http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/
* phalcon: http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/

1. Install httpd-tools
2.  execute the test to phalcon site:
  * ab -n 100 -c 10 http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/
3.  execute the test to wordpress site:
  * ab -n 100 -c 10 http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/
4.  execute the test to phalcon site:
  * ab -n 100 -c 10 http://ec2-52-12-196-112.us-west-2.compute.amazonaws.com/
5.  execute the test to wordpress site:
  * ab -n 100 -c 10 http://ec2-34-221-99-70.us-west-2.compute.amazonaws.com/

