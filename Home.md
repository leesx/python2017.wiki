Welcome to the python2017 wiki!

```
#coding=UTF-8
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from bs4 import BeautifulSoup
import time
import re
import urllib

driver = webdriver.Firefox()
driver.get("https://www.google.co.jp/imghp?source=lnms&tbm=isch")
# driver.get("https://www.google.co.jp/search?q=%E5%8C%97%E4%BA%AC&source=lnms&tbm=isch")

driver.find_element_by_id("lst-ib").send_keys(u"北京")
driver.find_element_by_id("_fZl").click()

locator = (By.ID, 'ires')
try:
	element = WebDriverWait(driver,10,0.5).until(EC.presence_of_all_elements_located(locator))
	con=driver.page_source
	soup = BeautifulSoup(con,'lxml',from_encoding='utf-8')
	#print soup.find_all(class_='rg_ic').p
	rgs = soup.find_all(class_='rg_ic')
	for img  in rgs:
		img_url = img.parent['href'][15:]
		print img_url
		urllib.urlretrieve(img_url,r'E:\\git2017\learn-python3\study-python\google_images')
		# pattern = re.findall(r'/imgres.*?imgurl=.*?',img.parent['href'],re.I)
		# print pattern
		# result = pattern.match(img.parent['href'])
		# print result.group(1,2)
	#print element
except Exception,e:
	print e
finally:
	driver.quit()

```