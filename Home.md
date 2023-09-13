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

### Retrieve Transactions

You have the capability to fetch transactions based on the cut date and various other parameters using the SuiteTalk Connector. Let's delve into the available parameters:

- `record_type`: This parameter allows you to specify the transaction record type, offering a range of options, including:
  - "salesOrder"
  - "invoice"
  - "purchaseOrder"
  - "estimate"
  - "opportunity"
  - "returnAuthorization"
  - "itemFulfillment"
  - "itemReceipt"
  - "vendorCredit"
  - "vendorPayment"
  - "inventoryAdjustment"
  - "creditMemo"
  - "inventoryTransfer"
- `kwargs`: Additional parameters that provide flexibility for fine-tuning and customization.

Here's an illustrative example of how to retrieve transactions with the SuiteTalk Connector:

```python
# Define filtering criteria using kwargs
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "end_date": "2022-02-05T16:00:00+00:00",
    "limit": 100,
    "inventory_detail": True,
    "subsidiary": "ABC",
}

# Acquire the initial result containing search information
result = soap_connector.get_transaction_result(
    "itemReceipt", **kwargs
)

records = soap_connector.get_transactions(
    "itemReceipt", result["records"], **kwargs
)
```

Additionally, you have the option to retrieve data using a search ID and page index, as demonstrated below:

```python
# Define the filtering criteria with search ID and page index
kwargs = {
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'page_index': 1, 
}

# Obtain the initial result containing search information using the search ID and page index
result = soap_connector.get_transaction_result(
    "itemReceipt", **kwargs
)

records = soap_connector.get_transactions(
    "itemReceipt", result["records"], **kwargs
)
```

The result data returned by the `get_transaction_result` method includes essential information:

```python
{
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'total_records': 85, 
   'total_pages': 1, 
   'page_index': 1, 
   'records': [....]
}
```

This method empowers you to retrieve transactions of the specified record type based on the provided parameters, granting you the flexibility to tailor your data retrieval process.

### Retrieve Items

To obtain specific items based on various criteria, you can harness the power of the SuiteTalk Connector. Let's break down the available parameters:

- `record_type`: This parameter specifies the item record type you intend to retrieve. You can select from the following options:
  - "product"
  - "inventory"
  - "inventorylot"
  - "pricelevel"
- `kwargs`: Additional parameters that offer advanced filtering and customization options.

Here's an example demonstrating how to retrieve items:

```python
# Set the filtering criteria using kwargs
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "end_date": "2022-02-05T16:00:00+00:00",
    "limit": 100,
    "subsidiary": "ABC",
    "item_types": [
        "inventoryItem",
        "lotNumberedInventoryItem",
    ],
    "custom_fields": {
        "custitem3": "kg",
    },
}

# Acquire the initial result containing search information
result = soap_connector.get_item_result(
    "inventoryLot", **kwargs
)

records = soap_connector.get_items(
    "inventoryLot", result["records"], **kwargs
)
```

Furthermore, you have the option to retrieve data using a search ID and page index, as demonstrated below:

```python
# Define the filtering criteria, including the search ID and page index
kwargs = {
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'page_index': 1, 
}

# Acquire the initial result containing search information using the search ID and page index
result = soap_connector.get_item_result(
    "inventoryLot", **kwargs
)

records = soap_connector.get_items(
    "itemReceipt", result["records"], **kwargs
)
```

The result data returned by the `get_item_result` method contains vital information:

```python
{
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'total_records': 85, 
   'total_pages': 1, 
   'page_index': 1, 
   'records': [....]
}
```

This method empowers you to access specific item records while providing flexibility in filtering and customization.

### Get Persons

You can also retrieve persons based on the cut date and other parameters using the SuiteTalk Connector. Here's an overview of the available parameters:

- `record_type`: The person record type. Choose from the following options:
  - "customer"
  - "vendor"
  - "company"
  - "contact"
- `kwargs`: Additional parameters for refining and customizing your query.

Here's an example of how to retrieve persons:

```python
# Define the filter criteria using kwargs
kwargs = {
    "cut_date": "2022-02-04T16:00:00+00:00",
    "limit": 100,
    "hours": 0.5,
    "subsidiary": "ABC",
}

# Obtain the initial result containing search information
result = soap_connector.get_person_result(
    "customer", **kwargs
)

records = soap_connector.get_persons(
    "customer", result["records"], **kwargs
)
```

Similarly, you have the option to retrieve data using a search ID and page index, as demonstrated below:

```python
# Define the filter criteria, including the search ID and page index
kwargs = {
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'page_index': 1, 
}

# Obtain the initial result containing search information
result = soap_connector.get_person_result(
    "customer", **kwargs
)

records = soap_connector.get_persons(
    "customer", result["records"], **kwargs
)
```

The result data returned by the `get_person_result` method contains crucial information:

```python
{
   'search_id': 'WEBSERVICES_xxxxxxxxxxxxxxxxxxxxxxxxx', 
   'total_records': 85, 
   'total_pages': 1, 
   'page_index': 1, 
   'records': [....]
}
```

This approach equips you to retrieve persons of the specified record type, enabling you to further tailor your data retrieval process as needed.

**Parameters within `kwargs` for `get_transaction_result`, `get_item_result`, and `get_person_result`:**

- `cut_date`: This parameter signifies the timestamp of the most recent cut-off date. Format: YYYY-MM-DDTHH:MM:SS.
- `end_date`: The concluding date for processing the request. Format: YYYY-MM-DDTHH:MM:SS.
- `hours`: The time span in

 hours, starting from the cut date.
- `inventory_detail` (for `get_transactions`): A boolean value indicating whether to obtain detailed inventory information.
- `subsidiary`: Denotes the subsidiary of the company.
- `item_types` (for `get_items`): A list enumerating the item record types to retrieve.
- `custom_fields` (for `get_items`): A dictionary specifying custom fields and their corresponding values to serve as filtering conditions.
- `search_id` (for pagination): Facilitates retrieval of prior search results.
- `page_index` (for pagination): Indicates the page index to retrieve from previous search results.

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
