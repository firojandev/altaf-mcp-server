{
  "mcpServers": {
    "altafs-calendar": {
      "command": "node",
      "args": ["/absolute/path/to/your/server.js"]
    }
  }
}


run with test
echo '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getMyCalendarDataByDate","arguments":{"date":"2026-03-25"}}}' | node server.js


connect with mysql database
# customers
echo '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getCustomers","arguments":{}}}' | node server.js

# invoices
echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"getInvoices","arguments":{}}}' | node server.js