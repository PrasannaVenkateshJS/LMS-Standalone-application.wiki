# Library Management System

> When debugging, novices insert corrective code;  
> experts remove defective codes.  
> -Richard Pattis
<!-- https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.pinterest.com%2Fpin%2F435441857696678052%2F&psig=AOvVaw0NM8Hv_bviap1feHZ1mzNW&ust=1642693858725000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCKC8meaVvvUCFQAAAAAdAAAAABAD -->
---

## SRS - Software Requirements Specifications document

**Authors:**  

- Prasanna Venkatesh J S  

- Mohammed Tariq  

- Senthilnathan S  

- Ramachandran S

**Date:** 22-01-2022  

**documentation version:** _`1.0.0`_  

---

**Table of content:**  
<!-- needs attention since some topics might be mixed cases. -->
- [Introduction](#Introduction)  

  - [Purpose](#Purpose)  

  - [Scope of the product](#Product-scope)  

  - [Definitions and Acronyms](#Definitions-and-Acronyms)  

- [General description](#General-description)  

  - [Product perspective](#Product-perspective)

  - [Product function](#Product-function)  

  - [user characteristics](#User-characteristics)

  - [General constraints](#General-constraints)

  - [Assumptions and dependencies](#Assumptions-and-dependencies)

- [Specifications](#Specifications)
  
  - [Functional requirements](#Functional-requirements)

  - [Non-Functional requirements](#Non-Functional-requirements)

  - [Interface](#Interface)  

---

## Introduction

### Purpose

The purpose of creating this software is to eliminate the usage of log books or any sort of records that keep track of the books that are issued, returned, bought and many more. Thereby, creating a user-interactive application that makes these processes easier than manually doing it.

### Product scope

The main scope of this document is the implementation of user-friendly software with a huge chunk of functionality that offers the end-users the capability of handling the simple but more efficient and effective ways to handle the library books and library management activities.

<!-- https://www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document -->

### Definitions and Acronyms

The following acronyms will be referenced in the document:

**SRS** - **S**oftware **R**equirements **S**pecification  

**IDE** - **I**ntegrated **D**evelopment **E**nvironment  

**Java** - Platform independent language  

**DFD** - **D**ata **F**low **D**iagram  

**ER** - **E**ntity **R**elationship  

**LMS** - **L**ibrary **M**anagement **S**ystem  

**DB** - **D**ata **B**ase  

## General description

### Product Perspective

The perspective of this new product is to deliver a software where the information of Librarian and books can be stored in a Data base for quick and easy access.  

### Product Function

#### Administrator(Admin)

- Admin should be able to insert, modify and delete librarians.  

- Can accpet or reject a new librarian according to the library policy or payment methods.  

- Can get the information (status report) of any Librarian.  

#### Librarian

- Librarian should be able to add, modify and view the books in library.  

- Can able to Issue book to the user(students) and view the status of issued book.  

- Can able to record the returned books.  

### User characteristics

The users who would use this product will be the Admin, who basically plays an important role in the organisation, and the Librarian who keep track of all the books that have gone in and out of the library.  

### General Constraints

- MySql Server must be online in order to access the data stored in the data bases.  

- Cannot be run on lower version of Windows.  

- Users must Enter correct username and pasword while logging in.  

### Assumptions and Dependencies

- Access to Internet Facilities.  

- Does the product meet the scope and demand of the customer?  

- Product User-Friendly and Easy-To-USe.  

## Specifications

### Functional Requirements

- The LMS should store all information about Admins,librarians and Books, their access keys and etc.  

- The LMS allow Admin to `Login` , See the List of Librarians, add or delete Librarian.  

- The LMS should support 500 patrons and 1000 requests/min simultaneously.  

- The LMS should allow librarians to add, delete and modify items in database, and check availability of the items.  

- The LMS should allow Librarians to Check the availability of Book.  

- The LMS should Throw a Success or error message(dialouge box) after every operation.  

- The LMS should provide access to previous Access-based database.  

### Non Functional Requirements

#### Performance Requirements

- The system shall accommodate high number of books and users without any fault.  

- Responses to view information shall take no longer than 5 seconds to appear on the screen.  

#### Safety Requirements

- System use shall not cause any harm to human users.  

#### Security Requirements

- System will use secured database.  

- Librarians can only able to modify add and delete books , they don't have access to view or delete other librarians which should only done by admin.  

- System will have different types of users and every user has access constraints.  

#### Error Handling

- LMS product shall handle expected and non-expected errors in ways that prevent loss in information and long downtime  period.  

### Interface

#### Hardware Interface

- The software may not need to communicate with the hardware as long as the hardware in which the software works is in good condition and is able to provide proper network connection.  

#### Software Interface

- As of now the software will be able to run on windows and interact with it.  

#### Communication Interface

- The product will need communication of the MYSql network server in order to store and retrive data from server when and wherever required  

---
