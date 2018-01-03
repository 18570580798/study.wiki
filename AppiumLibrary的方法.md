ELE Input Code   #模拟键盘输入
    [Arguments]    ${num}
    ${len}    Get Length    ${num}
    : FOR    ${i}    IN RANGE    ${len}
    \    ${j}    Evaluate    int(str(${num})[${i}])+7
    \    Press Keycode    ${j}

WM Is Element Exist  #判断元素是否存在
    [Arguments]    ${locator}
    ${status}    Run Keyword And Return Status    Wait Until Page Contains Element    ${locator}    1
    [Return]    ${status}

WM Swipe Down And Click Element   #下滑并点击元素
    [Arguments]    ${locator}    ${page_num}=10
    : FOR    ${i}    IN RANGE    ${page_num}
    \    ${status}    WM Is Element Exist    ${locator}
    \    run keyword if    '${status}'=='${True}'    run keywords    click element    ${locator}
    \    ...    AND    Exit For Loop
    \    ...    ELSE    Swipe By Percent    50    80    50
    \    ...    20    1000

ELE Add Goods
    [Arguments]    @{list}
    : FOR    ${i}    IN    @{list}
    \    WM Swipe Down And Click Element    //android.widget.TextView[@text=\"${i}\"]/..//android.widget.ImageView[@resource-id="com.jingdong.pdj:id/iv_goods_add"]