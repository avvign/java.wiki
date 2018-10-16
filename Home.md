	Account.java
package inheritenceExample;

public class Account {
	
	Long accNum;
	Double balance;
	Person AccHolder;
	public Account() {
		super();
	}
	public Account(Long accNum, Double balance, Person accHolder) {
		super();
		this.accNum = accNum;
		this.balance = balance;
		AccHolder = accHolder;
	}
	public Long getAccNum() {
		return accNum;
	}
	public void setAccNum(Long accNum) {
		this.accNum = accNum;
	}
	public Double getBalance() {
		return balance;
	}
	public void setBalance(Double balance) {
		this.balance = balance;
	}
	public Person getAccHolder() {
		return AccHolder;
	}
	public void setAccHolder(Person accHolder) {
		AccHolder = accHolder;
	}
	@Override
	public String toString() {
		return "\n"+"account number=" + accNum + "\n"
				+"balance=" + balance+"\n"
				+ "Account Holder name =" + AccHolder;
	}
	
	public final void deposit(Double amount){
		this.balance = this.balance+amount;
	}
	
	public Double withdraw(Double amount){
		if(this.balance<=0.0){
			return -1.0;
		}else if(this.balance<amount){
			return 0.0;
		}else{
		this.balance=this.balance-amount;
		return amount;
		}
	}
	
	

	

}




Person.java
package inheritenceExample;

public class Person {
	
	String name;
	float age;
	
	public Person(){
		
	}

	public Person(String name, float age) {
		super();
		this.name = name;
		this.age = age;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public float getAge() {
		return age;
	}

	public void setAge(float age) {
		this.age = age;
	}

	@Override
	public String toString() {
		return "" + name +"\n"+ "age = " + age;
	}
	
	
	
	

}






AccountTester.java
package inheritenceExampleTester;

import inheritenceExample.Account;
import inheritenceExample.Person;



public class AccountTester {
	
	public static void main(String args[]){
		
		
		Person person=new Person("smith",26);
		Person person1=new Person("kathy",26);

		Account account = new Account((long)(Math.random()*100000),3000.0,person);
		Account account1 = new Account((long)(Math.random()*100000),3000.0,person1);
		
		System.out.println("Account Details of smith: "+account);
		System.out.println();
		
		System.out.println("Account Details of kathy: "+account1);
		System.out.println();
		
		
		account.deposit(2000.00);
		System.out.println("after Rs.2000.0 deposit into smith account");
		System.out.println(account);

		System.out.println();
		System.out.println("after withdrawing rs.2000.0 from kathy account:");
		
		account1.withdraw(2000.0);
		System.out.println(account1);

	}
}









