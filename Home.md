# Welcome to the BSE Swine Lab API Wiki!

# APIs 
## Overview
The current system under use by the BSE Swine Monitoring Lab runs on a remote Ubuntu 18.04.6 LTS server with an HTTP server version of Apache/2.4.29 and a MySQL 5.7.42-0ubuntu0.18.04.1 server. The backend uses the Laravel 5.5.50 framework and PHP 7.2.24, along with Python 3.6.9. The APIs are constructed using the Laravel framework in conjunction with PHP code and Python scripts.

### Hourly_ Status API
We want the system to run this Hourly Status API every hour, which shall deliver system information to the server. This information includes a timestamp, the total RFID reads of the day, the number of reads for every reader, memory usage, storage usage, and disk station use.

### Capture Status API
The Capture Status API takes a .zip file and moves the components to a disk station.

### Log API
The Log API takes a .zip file with a log file inside and sends the communications.log file to the server.

### File Upload API
This API takes in a .zip file with contents from the `feeder_data_new_incremental `table from the Communications Hub, so that it can incrementally transfer all data from `feeder_data_new `to the server. This is done incrementally due to the magnitude of data contained in the `feeder_data_new `table. A large portion of this API is data validation. Data sent by this API must follow all the correct formats, timestamps, contain valid data, and be sent only in a sequential order.

# Conclusion
In conclusion, this project contains APIs to facilitate communication and data transmission between the Communications Hub and server, along with logging information for logistics purposes.