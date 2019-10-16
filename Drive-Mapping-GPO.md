Setting up GPO
> Server Manager > Tools > Group Policy Management >> SYS255 > Create a GPO...  
>> Add > Sales-Users  
>>> Remove > All Authenticated Users  
>>>> Group Policy Management > [New GPO] >> Edit  
>>>>> User Configuration > Preferences > Windows Settings > Drive Maps  
>>>>>> Drive Maps >> New > Mapped Drive > General  

    Location: \\FS01-Nurit\Sales
    Label as: Sales
    Drive Letter: Use: S

> Common > Run in logged... > Item-level targeting > Targeting  
>> Targeting Editor > New Item > Organizational Unit > SYS255  
>>> Restart  