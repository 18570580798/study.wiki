
新建配置文件以ini结尾
[config]
test_case_path=GDSN
test_case_pattern=commodity_infomation.py
desc_sys=GDSN
selenium_server=http:/192.168.21.77:4444/
desc_host=http://tstvr200000:8080/login.html
server_env=
[user]


构造用例集：
eg:
if __name__ == "__main__":
    suit = unittest.TestSuite()
    # suit.addTest(TestCoupon("test_a_login"))
    suit.addTest(TestCoupon("test_coupon_list"))
    runner = unittest.TextTestRunner()
    runner.run(suit)