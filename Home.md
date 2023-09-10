## Introduction

Welcome to the **SuiteTalk Connector** GitHub Wiki! The **SuiteTalk Connector** is a powerful integration tool designed to simplify your interactions with the NetSuite ERP (Enterprise Resource Planning) system using web services. By harnessing the capabilities of the SuiteTalk API, this connector empowers you to automate business processes, synchronize data, and create custom integrations with NetSuite.

The SuiteTalk Connector acts as a bridge between your application and NetSuite, abstracting the complexities of interacting with the underlying SuiteTalk API. This higher-level interface allows you to focus on your business logic instead of getting bogged down in low-level API implementation details.

### Key Features

Discover the key features that the SuiteTalk Connector offers:

1. **Authentication**: The connector handles secure authentication with NetSuite, ensuring authorized access to the API using the appropriate credentials.

2. **API Interaction**: It provides a simplified interface for making API requests to NetSuite, abstracting the underlying SOAP (Simple Object Access Protocol) communication and facilitating seamless integration with your application.

3. **Data Mapping**: The connector simplifies the mapping and transformation of data between your application and NetSuite's data model, ensuring smooth data synchronization and integration.

4. **Error Handling**: It includes comprehensive error handling mechanisms, allowing for robust error management and graceful recovery during API interactions.

5. **Performance Optimization**: The connector incorporates optimizations to enhance performance, such as request batching, minimizing network round trips, and optimizing data retrieval and update operations.

6. **Flexibility**: The SuiteTalk Connector is highly customizable and can be extended to accommodate specific integration requirements. It empowers developers to build tailored solutions that align with their unique business processes.

### Benefits of Using SuiteTalk Connector

Experience the following benefits by leveraging the SuiteTalk Connector:

- **Streamlined Integration**: Simplify the integration process, enabling efficient communication between your application and NetSuite.

- **Customizability**: Developers can extend and customize the connector to meet specific integration needs and business requirements.

- **Automation and Efficiency**: Automate business processes, improve efficiency, and reduce manual effort through integration capabilities.

- **Real-Time Data Sync**: Achieve real-time data synchronization between your application and NetSuite, ensuring accurate and up-to-date information.

Unlock the full potential of NetSuite's API with the SuiteTalk Connector. Seamlessly integrate, customize, and automate your business processes to harness the power of NetSuite.

## Installation

To install the SuiteTalk Connector using `pip` and Git, run one of the following commands:

```shell
$ python -m pip install SuiteTalk-Connector
```

or

```shell
$ python -m pip install 'git+ssh://git@github.com/ideabosque/suitetalk_connector.git@main#egg=suitetalk_connector'
```

## Configuration

To configure the NetSuite SuiteTalk Connector, follow these steps:

### .env File

1. Create a `.env` file in your project directory and configure it as shown below, replacing the placeholders with your actual NetSuite account information:

```plaintext
ACCOUNT=*******
CONSUMER_KEY=****************************************************************
CONSUMER_SECRET==****************************************************************
TOKEN_ID==****************************************************************
TOKEN_SECRET==****************************************************************
```

### netsuitemappings_soap.json File

2. Create a `netsuitemappings_soap.json` file in your project directory with the appropriate mappings for the desired transaction types, attributes, and data types. Here's an example configuration:

```json
{
  "transaction_data_type": {
    "salesOrder": "ns19:SalesOrder",
    "opportunity": "ns19:Opportunity",
    // ... other transaction types ...
  },
  // ... other mappings ...
}
```

This JSON file defines mappings for various data types used in your NetSuite integration.

### Sample Configuration

3. Set up the SuiteTalk Connector with the following sample Python code, which loads environment variables and initializes the connector:

```python
import logging
import os
import sys
import json
from dotenv import load_dotenv
from suitetalk_connector import SOAPConnector

logging.basicConfig(stream=sys.stdout, level=logging.INFO)
logger = logging.getLogger()

load_dotenv()
setting = {
    "ACCOUNT": os.getenv("ACCOUNT"),
    "CONSUMER_KEY": os.getenv("CONSUMER_KEY"),
    // ... other settings ...
}

soap_connector = SOAPConnector(logger, **setting)
```

Ensure you have the necessary Python packages installed, including `dotenv`, by running:

```shell
$ python -m pip install dotenv
```

Replace the path to the `netsuitemappings_soap.json` file with the correct location in your project directory.

With this configuration, you can use the `soap_connector` object to interact with the NetSuite SuiteTalk API.

## Usage

Explore examples of how to use the NetSuite SuiteTalk Connector:

### Get the ID of a Dropdown Custom Field for a Specific Record Type

Retrieve the ID value of a dropdown custom field using the `get_select_value_id` method:

```python
id = soap_connector.get_select_value_id(
    "To Be Determined",
    "custbody_carrier_other",
    record_type="salesOrder"
)
```

This method returns the ID value associated with the specified dropdown option.

### Get a Record by Its Internal ID

Retrieve a record by its internal ID using the `get_record` method:

```python
record = soap_connector.get_record(
    "purchaseOrder",
    "11234567"
)
```

This method returns the record object corresponding to the specified record type and internal ID.

### Get Transactions

Retrieve transactions based on the cut date and other parameters using the `get_transactions` method:

```python
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "limit": 100,
    "hours": 0.25,
    "inventory_detail": True,
    "subsidiary": "ABC",
}

transactions = soap_connector.get_transactions(
    "itemReceipt", **kwargs
)
```

This method retrieves transactions of the specified record type based on the provided parameters.

### Get Items

Retrieve items based on the cut date and other parameters using the `get_items` method:

```python
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "limit": 100,
    "hours": 1000,
    "subsidiary": "ABC",
    "item_types": [
        "inventoryItem",
        "lotNumberedInventoryItem",
    ],
    "custom_fields": {
        "custitem3": "kg",
    },
}

items = soap_connector.get_items("inventoryLot", **kwargs)
```

This method retrieves items of the specified record type based on the provided parameters.

### Get Persons

Retrieve persons based on the cut date and other parameters using the `get_persons` method:

```python
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "limit": 100,
    "hours": 0.5,
    "subsidiary": "ABC",
}

persons = soap_connector.get_persons("customer", **kwargs)
```

This method retrieves persons of the specified record type based on the provided parameters.

### Inserting or Updating Transactions

Use the `insert_update_transaction` function to insert new transactions into NetSuite or update

 existing ones:

```python
transaction_data = {
    "recordType": "salesOrder",
    "externalId": "12345",
    "transactionDate": "2023-01-15T10:00:00+00:00",
    "customerId": "123",
    // ... other transaction fields ...
}

result = soap_connector.insert_update_transaction(transaction_data)
```

This function inserts a new transaction or updates an existing one, based on the provided data.

### Inserting or Updating Persons (Customers, Vendors, etc.)

To insert new persons or update existing ones, use the `insert_update_person` function:

```python
person_data = {
    "recordType": "customer",
    "externalId": "CUST123",
    "name": "John Doe",
    "email": "john@example.com",
    // ... other person fields ...
}

result = soap_connector.insert_update_person(person_data)
```

This function inserts a new person (e.g., customer, vendor) or updates an existing one, based on the provided data.

### Inserting or Updating Items

Use the `insert_update_item` function to insert new items into NetSuite or update existing ones:

```python
item_data = {
    "recordType": "inventoryItem",
    "externalId": "ITEM123",
    "itemName": "Widget",
    // ... other item fields ...
}

result = soap_connector.insert_update_item(item_data)
```

This function inserts a new item or updates an existing one, based on the provided data.

## License

The **SuiteTalk Connector** is released under the MIT License.
