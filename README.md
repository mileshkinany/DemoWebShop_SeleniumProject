# DemoWebShop UI Test Automation (Selenium + pytest)

An educational homework project demonstrating automated browser UI testing for the **DemoWebShop** e-commerce demo site using **Selenium WebDriver** and **pytest**.

## Overview

This repository contains automated end-to-end and functional UI test scenarios covering core storefront workflows—such as navigation, search, product selection, cart management, and checkout/account flows—written as part of a QA/test automation training assignment.

## Tech Stack

- **Language:** Python
- **Browser Automation:** Selenium WebDriver
- **Test Runner:** pytest
- **Target Application:** DemoWebShop (`https://demowebshop.tricentis.com`)

## Project Structure

```text
├── pages/          # Page Object classes (locators and page actions)
├── tests/          # pytest test suites and test cases
├── conftest.py     # Fixtures (WebDriver setup/teardown, test config)
├── requirements.txt# Python dependencies
└── README.md       # Project documentation
