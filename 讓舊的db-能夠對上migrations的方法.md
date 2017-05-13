1. 首要先決條件: 由於我們要fake migrations跟當前db的版本是一致的  
**所以db跟models.py 裡面的欄位數、type跟db的要一樣, 以及models.py中不能有db沒有的model(也就是指db的table)**
2. 