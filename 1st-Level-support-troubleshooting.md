## General

## Sanity Check
### Basic Stuff
* Browse to SFOL from IE - is it up?  NO?!
  * Check that the web server and database servers are alive. 
  * Check that IIS and website are up
  * Check that SQL Server is alive - check the service and run a query
  * [More Information](#sfol-web)


* Are all the SFOL services up?
  * UDI?
  * OPC Data Service?
  * OPC Client Service (or services)?
  * Print Manager?

* OPC Server/PLCs
  * Is Kepware up?
  * Can you see data in the PLCs? on Quick Client?

### Advanced Stuff



## SFOL Web
* Try to browse to Shopfloor online at http://*ServerName*/SFOL/Login.aspx
  * If you get something like this:

        
       ![image](https://user-images.githubusercontent.com/22542311/34260079-4ce4b360-e66d-11e7-9396-ffa6bb97019c.png)

       this usually means that either:
       * you browsed to the wrong server - make sure the <servername> in the URL is correct
       * The server itself is down - PING or RDP to make sure
       * The IIS on the server is down 

 * If you get something like this:
![image](https://user-images.githubusercontent.com/22542311/34260266-f2415822-e66d-11e7-8253-3dc0d414d38d.png)

 This means that the web server is up but it encounters an error. If you browse from outside the server then the error is usually hidden (security reasons). If you RDP and browse again you'll usually see the actual error:
        ![image](https://user-images.githubusercontent.com/22542311/34260375-6830461a-e66e-11e7-8fb4-fcdafbb7ec7c.png)

   What this means usually is that either:
   * The server that host SQL Server is down. PING or RDP to make sure
   * The SQL Server service is down
   * There a network issue between the Web Server and the SQL server. Ping from within to make sure.


## SFOL Services/Components

## The support Dashboard

## Error/Audit Log

## UDI Events
