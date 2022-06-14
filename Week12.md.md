<h1>Notes</h1>

## Command Line

* ``` $ id tom 1>/dev/null/2>&1 ```
  ``` $ echo $? ``` type this to know whether your account exist or not

* ``` $ echo "tom" | passwd --stdin tom ``` to change account password, make sure you add "--stdin"

* ``` # which mv ``` which is use to find the executable file and to find a file

* ``` find ``` can be use to find normal and executable file but this command need to check the file 1 by 1 so it takes longer

* ``` -iname ``` means ignore the upper and uppercase

* * ``` t ``` means sticky bit, sticky bit means you can create a new file in your directory or someone's directory but only the owner that can delete the file that they made

* ``` touch {a..z}.txt ``` this code will create file from a to z immediately

* ``` -exec rm -f ``` this command is to remove the file

```
touch aabbcc 
updatedb 
locate aabbcc  
```

locate is to find a file in the database and can be use to find a normal ad executable file, make sure you type ``` updatedb ``` after you do ``` touch ```  to make the program work



```
id $1 1>/dev/null 2>&1
result=$(echo $?)

if [ $result -eq 0 ]
then
   echo "$1 exists"
else
   echo "$1 doesn't exist"
fi
```

If the result is equal to 0 then it success if its no then it fails
If you want to compare something make sure there's some space, ex [ $result -eq 0 ]



***


* Access : Read the file

* Modify : Modify the file

* Change : modify the file or modify the permission