1. set ROBOT_REMOTE_SERVER=http://devops.cn.wal-mart.com/wd/hub&pybot -e mongodb C:\Users\vn0hzdf\workspace2\GDSN\TestCase

2. pybot -d E:\\workspace\GDSN\logs E:\\workspace\GDSN\TestCase  将log打印在指定目录

3. set ltime=%date:~6,4%%date:~0,2%%date:~3,2%%time::=%     pybot -d E:\logs\MC\%ltime: =0% --test "Order" C:\Users\vn0hzdf\MC备份\MC\TestCase\ProductionEnvironmentOrder.robot   以当前时间为log目录名

