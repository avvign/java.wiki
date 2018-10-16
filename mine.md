//Bank.java

package com.capgemini.trg.service;

public class Bank {

	public long accountNumber;
	public double balance;
	public Human personDetails; //should come from human class
	
	public Bank() {
		super();
	}
	
	public Bank(long accountNumber, double balance, Human personDetails) {
		super();
		this.accountNumber = accountNumber;
		this.balance = balance;
		this.personDetails = personDetails;
	}
	public long getAccountNumber() {
		return accountNumber;
	}
	public void setAccountNumber(long accountNumber) {
		this.accountNumber = accountNumber;
	}
	public double getBalance() {
		return balance;
	}
	public void setBalance(double balance) {
		this.balance = balance;
	}
	public Human getPersonDetails() {
		return personDetails;
	}
	public void setPersonDetails(Human personDetails) {
		this.personDetails = personDetails;
	}
	
	@Override
	public String toString() {
		return "Account Number: " + accountNumber +"\nBalance: " + balance + "\nAccount Holder Details: " + personDetails;
	}
	
	public final void deposit(double amount){
		if (amount<=0){
			System.out.println("Please enter a valid amount.");
		} else {
			this.balance=balance+amount;
			System.out.println("Final balance= "+this.balance);
		}
	}
	
	public final void withdraw(double amount){
		if(amount>this.balance-500){
			System.out.println("You don't have sufficient balance");
		} else {
			this.balance=balance-amount;
			System.out.println("Final balance= "+this.balance);
		}
	}
	
}




//Human.java

package com.capgemini.trg.service;

public class Human {
	
	public String name;
	public int age;
	
	public Human() {
		super();

	}

	public Human(String name, int age) {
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

	public int getAge() {
		return age;
	}

	public void setAge(int age) {
		this.age = age;
	}

	@Override
	public String toString() {
		return "User Name: " + name + "\nUser's Age: " + age;
	}
	
}





//BankTester.java

package com.capgemini.trg.ui;

import com.capgemini.trg.service.Bank;
import com.capgemini.trg.service.Human;

public class BankTester {
	public static void main(String[] args) {
		Human human=new Human("Smith",26);
		Human human1=new Human("Kathy",22);
		
		Bank bank = new Bank((long)(Math.random()*100000),300.0,human);
		Bank bank1 = new Bank((long)(Math.random()*100000),200.0,human1);
		
		System.out.println("Account Details of smith: \n"+bank);
		System.out.println();
		
		System.out.println("Account Details of kathy: "+bank1);
		System.out.println();
		
		
		bank.deposit(2000.00);
		System.out.println("after Rs.2000.0 deposit into smith account");
		System.out.println(bank);

		System.out.println();
		System.out.println("after withdrawing rs.2000.0 from kathy account:");
		
		bank1.withdraw(2000.0);
		System.out.println(bank1);
		
	}
}
