Automated teller machine









1.public class Main{

double balance=10000;

String PIN="1234";

Boolean login(String enteredPIN){

return pin.equals(enteredpin);

}

public double getbalance(){

return balance;

}

public Boolean withdraw(double amount){

if(amount>0 \&\& amount<=balance){

balance-=amount;

return true;

}

return false;

}

public Boolean deposite(double amount){

if (amount>0){

balance+=amount;

return true;

}

return false;

}

public Boolean changepin(String oldpin,String newpin){

if(pin.equals(oldpin) \&\& newpin.length()==4){

pin=newpin;

return true;

}

return false;

}

