Pagination in react-static is no different than any other route.  When exporting your routes, you are expected to create a separate page for each page if needed, and only pass data to that route for the items on it.

Here is a very simple proof of concept function that demonstrates how to do this:
```javascript

export default {
  getRoutes: async () => {
    const { data: posts } = await axios.get('https://jsonplaceholder.typicode.com/posts')
    return [
      {
        path: '/',
        component: 'src/containers/Home',
      },
      ...makePageRoutes(posts, 10, {
        path: '/blog',
        component: 'src/containers/Blog'
      })
    ]
  }
}

function makePageRoutes (items, pageSize, route) {
  const itemsCopy = [...items] // Make a copy of the items
  const pages = [] // Make an array for all of the different pages

  while (itemsCopy.length) {
    // Splice out all of the items into separate pages using a set pageSize
    pages.push(itemsCopy.splice(0, pageSize))
  }

  // Move the first page out of pagination. This is so page one doesn't require a page number.
  const firstPage = pages.shift()

   const routes = [
    {
      ...route, // route defaults
      path: route.path, // the route path is used on its own for page 1
      getProps: async () => ({
        posts: firstPage // and only pass the first page as data
      })
    },

    ...pages.map((page, i) => ({ // map over each page to create an array of page routes, and spread it!
      ...route, // route defaults
      path: `${route.path}/page/${i + 2}`, // You can use a page-path style like this one or even something like `?page=`
      getProps: async () => ({
        posts: page // only pass the data for that page
      })
    }))
  ]


  return routes
}
```

Easy peezy!