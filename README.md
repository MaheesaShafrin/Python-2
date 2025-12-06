# Python-2
Write a program to calculate overtime pay of 10 employees. Overtime is paid at the rate of Rs.12.00 per hour for every hour worked above 40 hours. Assume that employee do not work for fractional part of an hour.
ovpay=0
sum=0
for i in range(1,11):
         print("Enter Working Hours of Emp ",i,":")
         h=int(input())
         if(h>40):
                extra=h-40
                ovpay=extra*12
                print("Over time pay of emp ",i," is ",ovpay)
                sum=sum+ovpay
         else:
                print("No Overtime Pay")
                print("Total Overtime Pay of all employees : ", sum)
Output:
Enter Working Hours of Emp 1 : 43
Over time pay of emp 1 is 36
Enter Working Hours of Emp 2 : 44
Over time pay of emp 2 is 48


