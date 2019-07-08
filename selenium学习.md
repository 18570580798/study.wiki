
创建配置文件以ini结尾

1.判断元素是否消失：is_displayed
WebDriverWait(driver,5).until_not(lambda driver:driver.find_element_by_id("loadingMessage").is_displayed())

2.get_property
driver.find_element_by_css_selector('input[id="vendor_name"]').get_property('value')

3.get_attribute
driver.find_element_by_xpath('//li[@id="product-table_previous"]').get_attribute('class')

4.python+selenium 滑动滚动条的操作：
target=driver.find_element_by_css_selector("div.bg-w.van-row>div:nth-child(15) div.m-t-5.c-3")       ###红色部分就是我们要定位的目标元素。
driver.execute_script("arguments[0].scrollIntoView();", target)
time.sleep(1)

5.expected_conditions应用：
EC.presence_of_element_located（）是确认元素是否已经出现了
EC.element_to_be_clickable（）是确认元素是否是可点击的
常用的判断条件：
title_is 标题是某内容
title_contains 标题包含某内容
presence_of_element_located 元素加载出，传入定位元组，如(By.ID, 'p')
visibility_of_element_located 元素可见，传入定位元组
visibility_of 可见，传入元素对象
presence_of_all_elements_located 所有元素加载出
text_to_be_present_in_element 某个元素文本包含某文字
text_to_be_present_in_element_value 某个元素值包含某文字
frame_to_be_available_and_switch_to_it frame加载并切换
invisibility_of_element_located 元素不可见
element_to_be_clickable 元素可点击
staleness_of 判断一个元素是否仍在DOM，可判断页面是否已经刷新
element_to_be_selected 元素可选择，传元素对象
element_located_to_be_selected 元素可选择，传入定位元组
element_selection_state_to_be 传入元素对象以及状态，相等返回True，否则返回False
element_located_selection_state_to_be 传入定位元组以及状态，相等返回True，否则返回False
alert_is_present 是否出现Alert
--------------------- 
python selenium2 中的显示等待WebDriverWait与条件判断expected_conditions举例:
#coding=utf-8
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.wait import WebDriverWait

base_url = "http://www.baidu.com"
driver = webdriver.Firefox()
driver.implicitly_wait(5)
'''隐式等待和显示等待都存在时，超时时间取二者中较大的'''
locator = (By.ID,'kw')
driver.get(base_url)

WebDriverWait(driver,10).until(EC.title_is(u"百度一下，你就知道"))
'''判断title,返回布尔值'''

WebDriverWait(driver,10).until(EC.title_contains(u"百度一下"))
'''判断title，返回布尔值'''

WebDriverWait(driver,10).until(EC.presence_of_element_located((By.ID,'kw')))
'''判断某个元素是否被加到了dom树里，并不代表该元素一定可见，如果定位到就返回WebElement'''

WebDriverWait(driver,10).until(EC.visibility_of_element_located((By.ID,'su')))
'''判断某个元素是否被添加到了dom里并且可见，可见代表元素可显示且宽和高都大于0'''

WebDriverWait(driver,10).until(EC.visibility_of(driver.find_element(by=By.ID,value='kw')))
'''判断元素是否可见，如果可见就返回这个元素'''

WebDriverWait(driver,10).until(EC.presence_of_all_elements_located((By.CSS_SELECTOR,'.mnav')))
'''判断是否至少有1个元素存在于dom树中，如果定位到就返回列表'''

WebDriverWait(driver,10).until(EC.visibility_of_any_elements_located((By.CSS_SELECTOR,'.mnav')))
'''判断是否至少有一个元素在页面中可见，如果定位到就返回列表'''

WebDriverWait(driver,10).until(EC.text_to_be_present_in_element((By.XPATH,"//*[@id='u1']/a[8]"),u'设置'))
'''判断指定的元素中是否包含了预期的字符串，返回布尔值'''

WebDriverWait(driver,10).until(EC.text_to_be_present_in_element_value((By.CSS_SELECTOR,'#su'),u'百度一下'))
'''判断指定元素的属性值中是否包含了预期的字符串，返回布尔值'''

#WebDriverWait(driver,10).until(EC.frame_to_be_available_and_switch_to_it(locator))
'''判断该frame是否可以switch进去，如果可以的话，返回True并且switch进去，否则返回False'''
#注意这里并没有一个frame可以切换进去

WebDriverWait(driver,10).until(EC.invisibility_of_element_located((By.CSS_SELECTOR,'#swfEveryCookieWrap')))
'''判断某个元素在是否存在于dom或不可见,如果可见返回False,不可见返回这个元素'''
#注意#swfEveryCookieWrap在此页面中是一个隐藏的元素

WebDriverWait(driver,10).until(EC.element_to_be_clickable((By.XPATH,"//*[@id='u1']/a[8]"))).click()
'''判断某个元素中是否可见并且是enable的，代表可点击'''
driver.find_element_by_xpath("//*[@id='wrapper']/div[6]/a[1]").click()
#WebDriverWait(driver,10).until(EC.element_to_be_clickable((By.XPATH,"//*[@id='wrapper']/div[6]/a[1]"))).click()

#WebDriverWait(driver,10).until(EC.staleness_of(driver.find_element(By.ID,'su')))
'''等待某个元素从dom树中移除'''
#这里没有找到合适的例子

WebDriverWait(driver,10).until(EC.element_to_be_selected(driver.find_element(By.XPATH,"//*[@id='nr']/option[1]")))
'''判断某个元素是否被选中了,一般用在下拉列表'''

WebDriverWait(driver,10).until(EC.element_selection_state_to_be(driver.find_element(By.XPATH,"//*[@id='nr']/option[1]"),True))
'''判断某个元素的选中状态是否符合预期'''

WebDriverWait(driver,10).until(EC.element_located_selection_state_to_be((By.XPATH,"//*[@id='nr']/option[1]"),True))
'''判断某个元素的选中状态是否符合预期'''
driver.find_element_by_xpath(".//*[@id='gxszButton']/a[1]").click()

instance = WebDriverWait(driver,10).until(EC.alert_is_present())
'''判断页面上是否存在alert,如果有就切换到alert并返回alert的内容'''
print instance.text
instance.accept()

details=driver.find_element_by_xpath("//table[@id='orderLineTable']/thead/tr")
            tds=details.find_elements_by_tag_name("td")
            list_area1=[u"商品名","UPC",u"部门",u"细分类",u"规格",u"单价",u"库存",u"数量",u"已拣数量",u"定案数量"]
            for j in range(len(tds)):
                self.assertEqual(tds[j].text, list_area1[j])
				
text=driver.find_element_by_css_selector('textarea[id="rcptResults"]').get_property('value') 
        print text
        text=text.decode('utf-8')
        for i in text:
#            self.assertIn(u"执行成功",i,"执行失败")  
            self.assertTrue(u"执行成功" in i,"执行失败")    

			
fr.click('xpath=>//*[@class="clearfix"]/div[2]//button')
#        path=os.path.abspath(u"./data/supplier_GLN_banding.xlsx")
#        print path
#        fr.input_text('css=>[id="filepath"]',r'C:\Users\vn0hzdf\workspace2\webSelenium\TestCase\GDSN\data\supplier_GLN_banding.xlsx')
#        sleep(3)
#        driver.find_element_by_xpath('//div[@id="batch-vendor-gln"]//button[text()="确定"]').click()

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



# coding=utf-8
from selenium import webdriver
from ITFramework import config,ITFrameworks
from time import sleep
from selenium.webdriver.support.wait import WebDriverWait
from selenium.webdriver.support.ui import Select
from selenium.webdriver.common.action_chains import ActionChains
import os,pymongo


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
    
def menu_select(driver,text1,text2):
    fr = ITFrameworks(driver)
    fr.wait(3)
    fr.click_text(text1)
    sleep(1)
    fr.click_text(text2)
    
def read(driver,section, option):  
    cf = config(driver)  
    os.chdir(os.path.dirname(__file__))
    config=cf.config(r'./GDSNconfig.ini')
    data=cf.read_config(section, option)
    return data

#def get_value_from_cell(driver,row_num,col_num):
#    """取表中单元格的值"""
#    Framework = ITFrameworks(driver)
#    Framework.wait(3)
##    row_col=driver.find_element_by_xpath(r"//form[@id='form2']//tbody//tr['"+row_num+"']/td['"+col_num+"']").text
#    row_col=driver.find_element_by_xpath(r"//tbody//tr['"+row_num+"']/td['"+col_num+"']").text
#    return row_col
    
#def select_by_text(driver,text,value):
#    Framework = ITFrameworks(driver)
#    Framework.click('css=>[id="form1"]')
#    Framework.select_by_visible_text('css=>[xpath="//td[contains(text(),'+text+')"]]',value)
    
    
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
    
def supplier_query(driver,txtVendorNbr=None,txtVendorDeptNbr=None,txtVendorName=None):
    """供应商相关信息查询"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    if txtVendorNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorNbr"))
        fr.input_text("css=>[id='txtVendorNbr']",txtVendorNbr)#输入V6
    if txtVendorDeptNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorDeptNbr"))
        fr.input_text("css=>[id='txtVendorDeptNbr']",txtVendorDeptNbr)#输入部门号
    if txtVendorName!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorName"))
        fr.input_text("css=>[id='txtVendorName']",txtVendorName)#输入供应商名称
    sleep(1)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_class_name("btn-success"))
    driver.find_element_by_class_name("btn-success").click()#点击查询
    
def supplier_without_gln_query(driver,txtVendorNbr=None,txtVendorDeptNbr=None,txtVendorName=None):
    """供应商相关信息查询"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    if txtVendorNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorNbr"))
        fr.input_text("css=>[id='txtVendorNbr']",txtVendorNbr)#输入V6
    if txtVendorDeptNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorDeptNbr"))
        fr.input_text("css=>[id='txtVendorDeptNbr']",txtVendorDeptNbr)#输入部门号
    if txtVendorName!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorName"))
        fr.input_text("css=>[id='txtVendorName']",txtVendorName)#输入供应商名称
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_css_selector('label[for="gln-binded"]'))
    driver.find_element_by_css_selector('label[for="gln-binded"]').click()
    sleep(1)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_class_name("btn-success"))
    driver.find_element_by_class_name("btn-success").click()#点击查询

def bundling(driver,vendor_nbr=None,supplier_name=None,GLN_no=None):
    """供应商绑定"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    driver.find_element_by_xpath('//*[@class="clearfix"]/div[3]//button').click()#点击GLN绑定按钮
    fr.input_text('css=>[id="vendor_nbr"]',vendor_nbr)#输入V6
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_css_selector('button[onclick="findVendor()"]'))
    driver.find_element_by_css_selector('button[onclick="checkVendor();"]').click()#点击检查按钮
    suppliername=driver.find_element_by_css_selector('input[id="vendor_name"]').get_property('value')#获取V6对应的供应商名称
    if supplier_name==suppliername:
#    assert (supplier_name, suppliername, "供应商名称校验失败")
        fr.input_text('css=>[id="vendor_gln"]',GLN_no)
    driver.find_element_by_xpath('//button[text()="确定"]').click()#点击确定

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
    
 
def subscription_query(driver,txtVendorNbr=None,txtDeptNbr=None,txtUPC=None):
    """订阅信息查询"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    if txtVendorNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtVendorNbr"))
        fr.input_text("css=>[id='txtVendorNbr']",txtVendorNbr)#输入V6
    if txtDeptNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtDeptNbr"))
        fr.input_text("css=>[id='txtDeptNbr']",txtDeptNbr)#输入部门号
    if txtUPC!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("txtUPC"))
        fr.input_text("css=>[id='txtUPC']",txtUPC)#输入upc
    sleep(1)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//button[text()='查询']"))
    driver.find_element_by_xpath("//button[text()='查询']").click()#点击查询  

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

def new_report_query(driver,vendorNbr=None,text=None,deptNbr=None,txtDealTime=["",""]):
    fr=ITFrameworks(driver)
    fr.wait(10)
    if vendorNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("vendorNbr"))
        fr.input_clear('css=>[id="vendorNbr"]')
        fr.input_text("css=>[id='vendorNbr']",vendorNbr)#输入供应商号
    if text!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("selectDivs"))
        Select(driver.find_element_by_id("selectDivs")).select_by_visible_text(text)
    if deptNbr!=None:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("deptNbr"))
        fr.input_clear('css=>[id="deptNbr"]')
        fr.input_text('css=>[id="deptNbr"]',deptNbr)
    if txtDealTime!=["",""]:
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_id("startDate"))
        driver.find_element_by_id("startDate").click
        driver.find_element_by_id("startDate").send_keys(txtDealTime[0])#开始时间
        driver.find_element_by_id("endDate").click
        driver.find_element_by_id("endDate").send_keys(txtDealTime[1])#结束时间
    sleep(2)
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath('//button[text()="查询"]'))
    driver.find_element_by_xpath('//button[text()="查询"]').click()
#def add_subscription(driver,vendor_nbr=None,):         
#def bundling_unbundling(driver,vendor_nbr=None,):
    
                 
def decide(driver,text1=None,text2=None):
    """决策"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    sleep(1)
    if text1=="接受":
        fr.click('xpath=>//tbody/tr[1]//button[text()="'+text1+'"]')#点击接受、拒绝、修改
        fr.input_text('css=>textarea[id="rcptFeedback"]',text2)#在反馈意见中输入
        fr.click('xpath=>//div[@id="modal-receipt"]//button[text()="反馈结果"]')
        sleep(1)
        fr.click('xpath=>//div[@class="jconfirm-box"]//button[text()="确定"]')
    if text1=="拒绝" or text1=="修改":
        fr.click('xpath=>//tbody/tr[1]//button[text()="'+text1+'"]')#点击接受、拒绝、修改
        fr.input_text('css=>textarea[id="rcptFeedback"]',text2)#在反馈意见中输入
        sleep(1)
        fr.click('xpath=>//div[@id="modal-receipt"]//button[text()="反馈结果"]')
    WebDriverWait(driver,15).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)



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
    
    
def Import(driver,num=None):
    """加入导出清单"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    sleep(1)
    driver.find_element_by_xpath('//tbody/tr[1]/td['+str(num)+']').click()#点击加入导出清单
    
def export(driver,text,id):
    """导出清单相关操作"""
    fr=ITFrameworks(driver)
    fr.wait(10)
#    Import(driver,num)
    fr.click('css=>[id="btnExportList"]')#点击导出商品清单
    sleep(1)
    driver.find_element_by_xpath("//button[text()='"+text+"']").click()#点击删除、清空、导出OIF/MPS
    sleep(1)
    driver.find_element_by_xpath('//div[@id="'+id+'"]//button[@class="close"]').click()#点击关闭按钮   
    sleep(1)
    
def bath_Import(driver):
    """批量加入导出清单"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    driver.find_element_by_xpath("//tbody/tr[1]/td[2]/input").click()
    driver.find_element_by_xpath("//tbody/tr[2]/td[2]/input").click()
    driver.find_element_by_xpath("//button[@class='btn btn-primary mrg-b-lg']").click()#点击批量加入导出清单
    sleep(1)
    
def add_user(driver,new_userid=None,user_name=None,id=None,deptNo=None,leader=None):
    """添加用户"""
    fr=ITFrameworks(driver)
    fr.wait(10)
    fr.click("css=>[id='btnAddUser']")#点击添加用户按钮
    fr.input_text("css=>[id='new_userid']",new_userid)#输入用户ID
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_class_name("btn-info"))
    sleep(1)
    driver.find_element_by_class_name("btn-info").click()#点击检查按钮
    WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_css_selector('input[id="new_username"]'))
    sleep(1)
    name=driver.find_element_by_css_selector('input[id="new_username"]').get_property('value')#获取ID对应的用户             
    if user_name==name:  #判断用户名是否与ID对应
        fr.click('css=>input[id="new_wmtype_sc"]')#勾选大卖场
        fr.click('css=>input[id="'+id+'"]')#勾选角色  id="new_roles_admin"为管理员   id="new_roles_read"为只读权限
        if id=="new_roles_mdse": #角色为采购
            fr.click('css=>button[data-id="selectDepts"]')
            sleep(1)
            driver.find_element_by_xpath("//li/a/span[contains(text(),'"+deptNo+"')]").click()#选择部门
        if id=="new_roles_ma": #角色为采购助理
            fr.click('css=>button[data-id="selectLeaders"]')
            sleep(1)
            driver.find_element_by_xpath("//li/a/span[contains(text(),'"+leader+"')]").click()#选择上级
    sleep(0.5)
    driver.find_element_by_class_name("btn-success").click()
    sleep(0.5)
    
def alter_user(driver,user_name=None):
    fr.input_text('css=>input[class="form-control input-sm"]',user_name)#结果中过滤
    ele_td=driver.find_element_by_xpath("//tbody/tr[1]/td[7]")
    ele_td.find_element_by_class_name("btn-success").click()#点击修改图标
    
def admin_permission(driver,text=None,id=None,V6=None):
    fr=ITFrameworks(driver)
    fr.wait(10)
    fr.click_text(text)
    fr.click("css=>[id='"+id+"']")  
    commodity_query(driver,txtVendor=V6)
    
def mongodb_update(driver,document=None,post=None):     
    client = pymongo.MongoClient('mongodb://gdsn:gdsn1@TSTVR600004:27017/')
    db = client['gdsn']    
    col = db[document]
    return col.update_many(*post) 
    
   

 
#coding=utf-8
from selenium import webdriver
import module.business_keyword as bk
from GDSN.module.ITFramework import config,ITFrameworks
import unittest,re,os,pymongo,time
from time import sleep
from selenium.webdriver.support.ui import Select
from selenium.webdriver.support.wait import WebDriverWait
class commodity_infos(unittest.TestCase):
    
    def setUp(self):
       self.driver=webdriver.Chrome(executable_path=r"C:\Users\vn0hzdf\workspace2\webSelenium\bin\chromedriver.cmd")
       self.driver.maximize_window()
       
    
    def test_commodity_query1(self):
        """商品信息单个条件查询"""
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        V6=self.config.read_config('commodity','V6')
        V6_many=self.config.read_config('commodity','V6_many')
        upc=self.config.read_config('commodity','upc')
        upc_many=self.config.read_config('commodity','upc_many')
        DeptNo=self.config.read_config('commodity','DeptNo')
        DeptNo_many=self.config.read_config('commodity','DeptNo_many')
        startDate=self.config.read_config('commodity','startDate')
        endDate=time.strftime('%Y-%m-%d')
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)#登录
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        """商品信息单个条件查询，V6查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        bk.commodity_query(self.driver, txtVendor=V6)#单条件V6查询
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，V6查询失败")
        sleep(1)
        """商品信息单个条件查询，多个V6查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        fr.input_clear('css=>[id="txtVendor"]')
        bk.commodity_query(self.driver, txtVendor=V6_many)#单条件多个V6查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，多个V6查询失败")       
        """商品信息单个条件查询，upc查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        fr.input_clear('css=>[id="txtVendor"]')#清空V6的输入框
        bk.commodity_query(self.driver,txtUPC=upc)#单条件upc查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[4]"))
        self.assertEqual(upc,driver.find_element_by_xpath("//table/tbody/tr[1]/td[4]").text,"商品信息单个条件查询，upc查询失败")
        sleep(1)
        """商品信息单个条件查询，多个upc查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        fr.input_clear('css=>[id="txtUPC"]')#清空upc的输入框
        bk.commodity_query(self.driver,txtUPC=upc_many)#单条件多个upc查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，多个upc查询失败")
        sleep(1)
        """商品信息单个条件查询，部门号查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        fr.input_clear('css=>[id="txtUPC"]') #清空upc的输入框
        bk.commodity_query(self.driver,txtDept=DeptNo)#单条件部门查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，按部门号查询失败")
        sleep(1)
        """商品信息单个条件查询，多个部门号查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        fr.input_clear('css=>[id="txtDept"]')#清空upc的输入框
        bk.commodity_query(self.driver,txtDept=DeptNo_many)#单条件多个部门号查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，按多个部门号查询失败")
        sleep(1)
        """商品信息单个条件查询，决策日期查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        sleep(1)
        driver.find_element_by_id("txtDept").clear()#清空部门的输入框
        bk.commodity_query(self.driver,txtDealTime=[startDate,endDate])#决策日期查询
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，按决策日期查询失败")
        sleep(1)  
        
        
        
    def test_commodity_query2(self):
        """商品信息单个条件查询，决策结果查询"""
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        GS1=self.config.read_config('commodity','GS1')
        dealResult=self.config.read_config('commodity','dealResult')
        dealResult=dealResult.decode('gbk')
        V6_many=self.config.read_config('commodity','V6_many')
        upc_many=self.config.read_config('commodity','upc_many')
        DeptNo_many=self.config.read_config('commodity','DeptNo_many')
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        """商品信息单个条件查询，GS1版本号查询"""
        fr.click("css=>[id='queryBtn']")#点击查询商品
        fr.input_text('css=>[id="txtVersion"]',GS1)
        sleep(1)
        driver.find_element_by_class_name("btn-info").click()#点击查询
        """商品信息单个条件查询，决策结果查询"""
        sleep(1)
        fr.click("css=>[id='queryBtn']",)
        sleep(1)
        driver.find_element_by_id("txtVersion").clear()#清空GS1版本号的输入框
        bk.commodity_query(self.driver,txtDealResult=dealResult)
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息单个条件查询，决策结果查询失败")
        """查看商品详情"""
        upc1=driver.find_element_by_xpath("//tbody/tr[1]/td[4]").text
        sleep(1)
        driver.find_element_by_xpath("//tbody/tr[1]/td[1]").click()#点击加号按钮
        sleep(1)
        self.assertEqual(upc1,driver.find_element_by_xpath("//table[@class='table table-hover table-striped']/tbody/tr[1]/td").text, "查看商品清单失败")
        sleep(1)
      
    def test_commodity_query3(self):
        """商品信息组合条件查询"""
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        V6=self.config.read_config('commodity','V6')
        upc=self.config.read_config('commodity','upc')
        DeptNo=self.config.read_config('commodity','DeptNo')
        startDate=self.config.read_config('commodity','startDate')
        endDate=time.strftime('%Y-%m-%d')
        dealResult=self.config.read_config('commodity','dealResult')
        dealResult=dealResult.decode('gbk')
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        """商品信息组合条件查询，V6+upc"""
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(self.driver,txtVendor=V6,txtUPC=upc)
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual(upc,driver.find_element_by_xpath("//table/tbody/tr[1]/td[4]").text,"商品信息组合条件查询，V6+upc查询失败")
        """商品信息组合条件查询，V6+upc+部门"""
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(self.driver,txtDept=DeptNo)
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息组合条件查询，V6+upc+部门查询失败")
        """商品信息组合条件查询，V6+upc+部门+决策日期"""
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(self.driver,txtDealTime=[startDate,endDate])
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息组合条件查询，V6+upc+部门+决策日期查询失败")
        """商品信息组合条件查询，V6+upc+部门+决策日期+决策结果"""
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(self.driver,txtDealResult=dealResult)
        sleep(1)
        WebDriverWait(driver,5).until(lambda driver:driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]"))
        self.assertEqual("1",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"商品信息组合条件查询，V6+upc+部门+决策日期+决策结果查询失败")

    
    def test_decide(self):
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        upc=self.config.read_config('commodity_decide','upc')
        upc1=int(upc)
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        """决策接受"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc1},{"$set":{"UPC_NBR":upc1,"WM_RECEIPT":"00-NEW"}}))
        fr.click("css=>[id='queryBtn']")#点击查询
        bk.commodity_query(driver,txtVendor="187039",txtUPC=upc,txtDealResult="未决策")
        sleep(1)
        bk.decide(self.driver,text1="接受",text2=u"产品还行")       
        self.assertEqual(u"没有数据",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"决策接受失败")
        fr.click("css=>[id='queryBtn']")#点击查询
        bk.commodity_query(driver,txtDealResult="接受")
        self.assertEqual(u"接受",driver.find_element_by_xpath("//table/tbody/tr[1]/td[6]").text,"决策接受失败")
        """决策拒绝"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc1},{"$set":{"UPC_NBR":upc1,"WM_RECEIPT":"00-NEW"}}))
        sleep(1)
        fr.click("css=>[id='queryBtn']")#点击查询
        sleep(1)
        bk.commodity_query(driver,txtDealResult="未决策")
        bk.decide(self.driver,text1="拒绝",text2=u"产品不行")     
#        self.assertEqual(u"没有数据",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"决策拒绝失败")
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(driver,txtDealResult="拒绝")
        self.assertEqual(u"拒绝",driver.find_element_by_xpath("//table/tbody/tr[1]/td[6]").text,"决策拒绝失败")
        """决策修改"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc1},{"$set":{"UPC_NBR":upc1,"WM_RECEIPT":"00-NEW"}}))
        sleep(1)
        fr.click("css=>[id='queryBtn']")
        sleep(1)
        bk.commodity_query(driver,txtDealResult="未决策")
        bk.decide(self.driver,text1="修改",text2=u"产品不行")     
        self.assertEqual(u"没有数据",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"决策修改失败")
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(driver,txtDealResult="修改")
        self.assertEqual(u"修改",driver.find_element_by_xpath("//table/tbody/tr[1]/td[6]").text,"决策修改失败")       
              
    def test_batch_decide(self):
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        upc1=self.config.read_config('commodity_bath_decide','upc1')
        upc_1=int(upc1)
        upc2=self.config.read_config('commodity_bath_decide','upc2')
        upc_2=int(upc2)
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        """批量接受"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_1},{'$set':{"UPC_NBR":upc_1,"WM_RECEIPT":"00-NEW"}}))
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_2},{'$set':{"UPC_NBR":upc_2,"WM_RECEIPT":"00-NEW"}}))
        fr.click("css=>[id='queryBtn']") 
        bk.commodity_query(self.driver,txtUPC=(upc1,upc2),txtDealResult="未决策")
        bk.batch_decide(self.driver, num=5, text=u"可以")           
        sleep(1)
        fr.click("css=>[id='queryBtn']") 
        bk.commodity_query(self.driver,txtDealResult="接受") #txtVendor="187039",txtUPC="691462121086,691462122215"
        WebDriverWait(driver,10).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)
        self.assertEqual(u"接受",driver.find_element_by_xpath("//tbody/tr[1]/td[6]").text,"批量决策接受失败")
        self.assertEqual(u"接受",driver.find_element_by_xpath("//tbody/tr[2]/td[6]").text,"批量决策接受失败")
        """批量拒绝"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_1},{'$set':{"UPC_NBR":upc_1,"WM_RECEIPT":"00-NEW"}}))
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_2},{'$set':{"UPC_NBR":upc_2,"WM_RECEIPT":"00-NEW"}}))
        sleep(1)
        fr.click("css=>[id='queryBtn']")  
        sleep(1)
        bk.commodity_query(self.driver,txtDealResult="未决策")
        bk.batch_decide(self.driver, num=4, text=u"不可以")
        sleep(1)
#        self.assertEqual(u"没有数据",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"决策拒绝失败")
        fr.click("css=>[id='queryBtn']") 
        bk.commodity_query(self.driver,txtDealResult="拒绝") #txtVendor="187039",txtUPC="691462121086,691462122215"
        WebDriverWait(driver,10).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)
        self.assertEqual(u"拒绝",driver.find_element_by_xpath("//tbody/tr[1]/td[6]").text,"批量决策拒绝失败")
        self.assertEqual(u"拒绝",driver.find_element_by_xpath("//tbody/tr[2]/td[6]").text,"批量决策拒绝失败")
        """批量修改"""
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_1},{'$set':{"UPC_NBR":upc_1,"WM_RECEIPT":"00-NEW"}}))
        bk.mongodb_update(self.driver, document='product', post=({"UPC_NBR":upc_2},{'$set':{"UPC_NBR":upc_2,"WM_RECEIPT":"00-NEW"}}))
        sleep(1)
        fr.click("css=>[id='queryBtn']")  
        sleep(1)
        bk.commodity_query(self.driver,txtDealResult="未决策")
        bk.batch_decide(self.driver, num=3, text=u"改下包装")
        sleep(1)
#        self.assertEqual(u"没有数据",driver.find_element_by_xpath("//table/tbody/tr[1]/td[1]").text,"决策修改失败")
        fr.click("css=>[id='queryBtn']") 
        bk.commodity_query(self.driver,txtDealResult="修改") #txtVendor="187039",txtUPC="691462121086,691462122215"
        WebDriverWait(driver,10).until(lambda driver:driver.find_element_by_css_selector('img[id="loadingImg"]').is_displayed()==False)
        self.assertEqual(u"修改",driver.find_element_by_xpath("//tbody/tr[1]/td[6]").text,"批量决策修改失败")
        self.assertEqual(u"修改",driver.find_element_by_xpath("//tbody/tr[2]/td[6]").text,"批量决策修改失败")
        
    def test_Import_export(self):
        driver=self.driver
        fr=ITFrameworks(self.driver)
        fr.wait(10)
        os.chdir(os.path.dirname(__file__)) #设置文件当前的活动目录
        self.config=config(r'./module/GDSNconfig.ini')
        user_p_assistant=self.config.read_config('user','user_p_assistant')
        passwd_p_assistant=self.config.read_config('user','passwd_p_assistant')
        bk.login(self.driver,user_p_assistant,passwd_p_assistant)
        sleep(1)
        bk.menu_select(self.driver,u"商品管理",u"商品信息")
        fr.click("css=>[id='queryBtn']")
        bk.commodity_query(driver,txtDealResult="接受")
        """加入导出清单"""
        bk.Import(self.driver,num=7)#加入导出清单
        self.assertEqual("已在导出清单",driver.find_element_by_xpath("//tbody/tr[1]/td[7]").text, "加入导出清单失败")
        self.assertEqual("1", driver.find_element_by_id("exportCount").text, "加入导出清单失败")
        """删除导出清单记录"""
        bk.export(self.driver, text="删除",id="modal-product-export")
        self.assertEqual("0", driver.find_element_by_id("exportCount").text, "删除清单失败")
        """清空导出清单记录"""
        bk.Import(self.driver,num=7)#加入导出清单
        bk.export(self.driver, text="清空",id="modal-product-export")
        self.assertEqual("0", driver.find_element_by_id("exportCount").text, "清空清单失败")
#        """导出OIF/MPS清单记录"""
#        bk.Import(self.driver,num=7)#加入导出清单       
#        fr.click('css=>[id="btnExportList"]')#点击导出商品清单
#        sleep(1)
#        driver.find_element_by_xpath("//button[text()='导出OIF/MPS']").click()     
#        self.assertEqual("0", driver.find_element_by_id("exportCount").text, "导出OIF/MPS失败")
        """批量加入导出清单"""
        sleep(1)
        bk.bath_Import(self.driver)
        self.assertEqual("2", driver.find_element_by_id("exportCount").text, "批量加入导出清单失败")
        
        
        
             
    def tearDown(self):
        self.driver.quit()
    
 
if __name__ == "__main__":
    unittest.main() 
     

   
    



