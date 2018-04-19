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



# coding=utf-8
from selenium import webdriver
from ITFramework import config,ITFrameworks
from time import sleep
from selenium.webdriver.support.wait import WebDriverWait
from selenium.webdriver.support.ui import Select
from selenium.webdriver.common.action_chains import ActionChains
import os,pymongo

def read(driver,section, option):  
    cf = config(driver)  
    os.chdir(os.path.dirname(__file__))
    config=cf.config(r'./GDSNconfig.ini')
    data=cf.read_config(section, option)
    return data

def login(driver, username=None, password=None):
    fr = ITFrameworks(driver)
    fr.open(r"http://tstvr200000:8080/login.html")
    fr.wait(3)
    fr.click("css=>[id='loginBtn']")
    sleep(1)
    fr.input_clear('css=>[id="userid"]')
    fr.input_text('css=>[id="userid"]', str(username))
    fr.wait(3)
    fr.input_text('css=>[id="pass"]', str(password))
    fr.click('css=>[id="btnLogin"]')
    sleep(1)

def commodity_query(driver,txtVendor=None,txtUPC=None,txtDept=None,txtItem=None,txtDealTime=["",""],txtDealResult=None):
    """商品相关信息查询"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    if txtVendor!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendor"))
        fr.input_text("css=>[id='txtVendor']",txtVendor)#输入V6
    if txtUPC!=None:
        if isinstance(txtUPC,tuple):
            WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtUPC"))
            fr.input_text("css=>[id='txtUPC']",txtUPC[0]+','+txtUPC[1])#输入UPC
        else:
            WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtUPC"))
            fr.input_text("css=>[id='txtUPC']",txtUPC)#输入UPC
    if txtDept!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtDept"))
        fr.input_text("css=>[id='txtDept']",txtDept)#输入部门号
    if txtItem!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtItem"))
        fr.input_text("css=>[id='txtItem']",txtItem)#输入商品号
    if txtDealTime!=["",""]:     
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("startDate"))
        driver.find_element_by_id("startDate").click
        driver.find_element_by_id("startDate").send_keys(txtDealTime[0])#开始时间
        driver.find_element_by_id("endDate").click
        driver.find_element_by_id("endDate").send_keys(txtDealTime[1])#结束时间
    if txtDealResult!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("dealResult"))
        sleep(1)
        Select(driver.find_element_by_id("dealResult")).select_by_visible_text(txtDealResult)#选择决策结果
    sleep(1)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_class_name("btn-primary"))
    driver.find_element_by_class_name("btn-primary").click()#点击查询

def unbundling(driver,vendor_nbr=None,supplier_name=None,GLN_no=None):
    """供应商解绑"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    fr.click('css=>[id="unbindVendor"]')#点击GLN解绑按钮
    fr.input_text('css=>[id="unVendorNbr"]',vendor_nbr)#输入V6
    sleep(1)
    WebDriverWait(driver,10).until(lambda driver:driver.find_element_by_css_selector('button[onclick="findVendor()"]'))
    driver.find_element_by_css_selector('button[onclick="findVendor()"]').click()
    suppliername=driver.find_element_by_css_selector('input[id="unVendorName"]').get_property('value')#获取V6对应的供应商名称
    assert (supplier_name, suppliername, "供应商名称校验失败")
    GLNno=driver.find_element_by_css_selector('input[id="unVendorGln"]').get_property('value')#获取V6对应的GLN号码
    assert (GLN_no,GLNno)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_css_selector('button[onclick="unbind()"]'))
    driver.find_element_by_css_selector('button[onclick="unbind()"]').click()#点击解除绑定

def accuracy_rate_report_query(driver,num=None,verdorNbr=None,text=None,deptNbr=None,txtDealTime=["",""]):
    fr=ITFrameworks(driver)
    fr.wait(10)
    if num==1:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']'))
        sleep(1)
        driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']').click()
        if verdorNbr!=None:
            fr.input_clear('css=>[id="verdorNbr"]')
            fr.input_text("css=>[id='verdorNbr']",verdorNbr)#输入供应商号
    if num==2:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']'))
        sleep(1)
        driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']').click()        
        if text!=None:
            Select(driver.find_element_by_id("selectDivs")).select_by_visible_text(text)
    if num==3:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']'))
        driver.find_element_by_xpath('//div[@class="form-group"]/input['+str(num)+']').click()
        if deptNbr!=None:
            WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("verdorNbr"))
            fr.input_clear('css=>[id="verdorNbr"]')
            fr.input_text('css=>[id="verdorNbr"]',deptNbr)
    if txtDealTime!=["",""]:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("startDate"))
        driver.find_element_by_id("startDate").click
        driver.find_element_by_id("startDate").send_keys(txtDealTime[0])#开始时间
        driver.find_element_by_id("endDate").click
        driver.find_element_by_id("endDate").send_keys(txtDealTime[1])#结束时间
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath('//button[text()="查询"]'))
    driver.find_element_by_xpath('//button[text()="查询"]').click()   

def batch_decide(driver,num=None,text=None):
    """批量决策"""
    fr=ITFrameworks(driver)
    fr.wait(10)   
    fr.click('xpath=>//tbody/tr[1]/td[2]/input')#选中第一条数据
    fr.click('xpath=>//tbody/tr[2]/td[2]/input')#选中第二条数据
    if num==5:
        fr.click('xpath=>//*[@class="clearfix"]/div['+str(num)+']//button')#3:批量修改;4:批量拒绝;5:批量接受  
        fr.input_text('css=>textarea[id="rcptFeedbacks"]',text) 
        js='document.getElementById("modal-batch-receipt").scrollTop=10000'
        driver.execute_script(js)
        sleep(1)        
        fr.click('xpath=>//div[@id="modal-batch-receipt"]//button[text()="反馈结果"]')
        fr.click('xpath=>//button[text()="确定"]')#点击确定、取消
    if num==4 or num==3:
        fr.click('xpath=>//*[@class="clearfix"]/div['+str(num)+']//button')#3:批量修改;4:批量拒绝;5:批量接受  
        fr.input_text('css=>textarea[id="rcptFeedbacks"]',text) 
        js='document.getElementById("modal-batch-receipt").scrollTop=10000'
        driver.execute_script(js)
        sleep(1)        
        fr.click('xpath=>//div[@id="modal-batch-receipt"]//button[text()="反馈结果"]')
    sleep(1)
    WebDriverWait(driver,15).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)
    text=driver.find_element_by_css_selector('textarea[id="rcptResults"]').get_property('value') 
    text=text.decode('utf-8')
    for i in text: 
        assert(u"执行成功" in i,"执行失败")           
    js='document.getElementById("modal-batch-receipt").scrollTop=0'
    driver.execute_script(js)
    sleep(0.5)
    assert driver.find_element_by_xpath('//div[text()="批量任务执行完成！"]').is_displayed()      
    driver.find_element_by_class_name("messenger-close").click()
    sleep(1)
    driver.find_element_by_xpath("//div[@id='modal-batch-receipt']//button[@class='close']").click()
    WebDriverWait(driver,10).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)


def mongodb_update(driver,document=None,post=None):     
    client = pymongo.MongoClient('mongodb://gdsn:gdsn1@TSTVR600004:27017/')
    db = client['gdsn']    
    col = db[document]
    return col.update_many(*post) 


#coding=utf-8
from selenium import webdriver
import module.business_keyword as bk
from GDSN.module.ITFramework import config,ITFrameworks
import unittest,re,os,time
from time import sleep
from selenium.webdriver.support.ui import Select
from selenium.webdriver.support.wait import WebDriverWait
class commodity_item_changes(unittest.TestCase):
    def setUp(self):
       self.driver=webdriver.Chrome(executable_path=r"C:\Users\vn0hzdf\workspace2\webSelenium\bin\chromedriver.cmd")
       self.driver.maximize_window()
       
    def test_item_change_query1(self):
        """旧品维护单个条件查询"""
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        V6=self.config.read_config('item_change','V6')
        V6_many=self.config.read_config('item_change','V6_many')
        upc=self.config.read_config('item_change','upc')
        upc_many=self.config.read_config('item_change','upc_many')
        DeptNo=self.config.read_config('item_change','DeptNo')
        DeptNo_many=self.config.read_config('item_change','DeptNo_many')
        itemNo=self.config.read_config('item_change','itemNo')
        itemNo_many=self.config.read_config('item_change','itemNo_many')
        startDate=self.config.read_config('item_change','startDate')
        endDate=str(time.strftime('%Y-%m-%d'))
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)#登录
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"旧品维护")
        """旧品维护单个条件查询，V6查询"""
        sleep(1)
        fr.click("css=>[id='queryBtn_change']")#点击查询商品
        bk.commodity_query(self.driver, txtVendor=V6)#单条件V6查询
        sleep(1)
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"旧品维护单个条件查询，V6查询失败")
        sleep(1)

    def test_decide(self):
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        V6=self.config.read_config('item_change_decide','V6')
        upc=self.config.read_config('item_change_decide','upc')
        upc1=int(upc)
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"旧品维护")
        """决策接受"""
        bk.mongodb_update(self.driver, document='item_change', post=({"UPC_NBR":upc1},{"$set":{"UPC_NBR":upc1,"WM_RECEIPT":"00-NEW","FEEDBACK_TYPE":"00-NEW"}}))
        fr.click("css=>[id='queryBtn_change']")#点击查询
        bk.commodity_query(driver,txtVendor=V6,txtUPC=upc,txtDealResult="未决策")
        sleep(1)
        bk.decide(self.driver,text1="接受",text2=u"产品还行")
        sleep(1)       
        fr.click("css=>[id='queryBtn_change']")#点击查询
        bk.commodity_query(driver,txtDealResult="接受")
        self.assertEqual(u"接受",driver.find_element_by_xpath("//table/tbody/tr[1]/td[6]").text,"决策接受失败")

  def tearDown(self):
        self.driver.quit()
    
 
if __name__ == "__main__":
    unittest.main() 

