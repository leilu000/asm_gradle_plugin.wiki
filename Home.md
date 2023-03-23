10.Total size(include armeabi and arm64-v8a)：6M->60M
<img width="415" alt="image" src="https://user-images.githubusercontent.com/15362883/227083117-227b3958-e423-4870-bc05-1885ab40e49f.png">
When installed on an Android device, the amount of storage space consumed increases as the number of mini app increases
<img width="207" alt="image" src="https://user-images.githubusercontent.com/15362883/227083189-4e3745b4-20ce-484a-8a8b-0d0cc077b488.png">

11.Only luanch native app：119M
<img width="415" alt="image" src="https://user-images.githubusercontent.com/15362883/227083269-adcb78e3-0224-4620-bca3-9335a7907c0e.png">
When luanch native app and Deposits miniapp：218.6M
<img width="415" alt="image" src="https://user-images.githubusercontent.com/15362883/227083331-84aa276c-75aa-432b-a731-fa311646d99d.png">
After close Deposites miniapp:200M
<img width="415" alt="image" src="https://user-images.githubusercontent.com/15362883/227083413-69af26ff-743e-4739-a32d-b3584b7756b2.png">
Summarize:
1.When you open an miniapp, the memory will increase by a constant value, which varies depending on the actual memory usage of the miniapp
2.Closing miniapp reduces memory by a certain amount, but is higher than opening only native apps