1.判断元素是否消失：is_displayed
WebDriverWait(driver,5).until_not(lambda driver:driver.find_element_by_id("loadingMessage").is_displayed())

2.get_property
driver.find_element_by_css_selector('input[id="vendor_name"]').get_property('value')

3.get_attribute
driver.find_element_by_xpath('//li[@id="product-table_previous"]').get_attribute('class')

