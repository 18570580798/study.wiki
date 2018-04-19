1.判断元素是否消失：is_displayed
WebDriverWait(driver,5).until_not(lambda driver:driver.find_element_by_id("loadingMessage").is_displayed())

2.get_property
driver.find_element_by_css_selector('input[id="vendor_name"]').get_property('value')

3.get_attribute
driver.find_element_by_xpath('//li[@id="product-table_previous"]').get_attribute('class')

# coding=utf-8
from selenium import webdriver
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait,Select
from selenium.webdriver.common.by import By
import ConfigParser

class config(object):
    
    def __init__(self, filename):
         self.config=ConfigParser.ConfigParser()
         self.config.read(filename)
    #读配置文件    
    def read_config(self,section, option):
        return self.config.get(section, option)  


