### React router dom
```
$cd mern-blog/client
$npm install react-router-dom
```
to use
```
import { BrowserRouter as Router,  Route, Routes} from 'react-router-dom'
```
App.js
```
<Router>
      <Navbar/>
    <div className="max-w-screen-md mx-auto pt-20">
      <Routes>
      <Route path='/' element={<Home />} />
        <Route path='/home' element={<Home />} />
        <Route path='/about' element={<About />} />
        <Route path='/article/:name' element={<Article/>} />
        <Route path='/articlelist' element={<ArticleList />} />
        <Route path='*' element={<Notfound />} />
      </Routes>
    </div>
    </Router>
```