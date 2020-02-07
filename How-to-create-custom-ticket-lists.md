To create custom ticket lists you have to be using v4.6.1+ of OpenSupports.

1. Open your  `index.php` file
2. Go inside `<body>` tag
3. Create an array of objects called `window.customTicketList` in a `<script>` tag after `<div id="app"></div>`.Each element of the array represents a different custom list.

Each object of the array `window.customTicketList` has to have this structure : 
> {
      'title': ' ',
      'filters': {}
   }

For example : 
   >{
      'title': 'My First Custom List',
      'filters': {
         'priority': '[0,2]',
         'closed': 1,
         'query': 'dog'
      }
   }

4. Save your file.
5. You should be able to see your custom lists in the admin panel in the ticket section.