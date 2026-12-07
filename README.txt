ADS Manpower Solutions - website folder
=======================================
Frontend (open index.html in a browser):
  index.html      Home           about.html     About Us
  services.html   Services       industries.html Industries
  jobs.html       Find Jobs      gallery.html   Gallery
  hire.html       Hire Manpower + Apply for Job
  clients.html    Clients        contact.html   Contact Us
  dashboard.html  Admin dashboard (demo PIN in js/app.js)
  css/style.css   all styling
  js/app.js       login popup, forms, local data, jobs, gallery, home panels, dashboard

Backend (backend/): Django starter, NOT connected to the pages yet and not tested.
  cd backend && pip install -r requirements.txt
  python manage.py makemigrations core && python manage.py migrate
  python manage.py createsuperuser && python manage.py runserver
  Admin panel: /admin/    API: /api/login/ /api/hire/ /api/apply/ /api/contact/ /api/jobs/

Note: right now the pages store data only in the visitor's own browser (localStorage).
Connecting js/app.js to the /api/ endpoints is the next step.
