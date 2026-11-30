# FleetX | Parcel Delivery & Fleet Management

FleetX is a full-stack web application for managing a parcel from booking to delivery. A customer books a parcel, a dispatcher assigns a rider with enough vehicle capacity, and the rider updates the delivery status so the customer can follow its progress.

**Developer** · Sakhawat Hossain  
**Tech stack** · React, Vite, Tailwind CSS, Leaflet, Node.js, Express, Prisma and PostgreSQL

## What I Built

| Workspace | What users can do |
| --- | --- |
| **Customer** | Book a parcel with pickup and drop-off locations, track it on a map and timeline, and review delivery history and notifications. |
| **Dispatcher (Admin)** | Manage riders and vehicles, view fleet locations, compare riders for a parcel, plan routes and review delivery reports. |
| **Rider** | View assigned parcels, share a location from the browser, navigate between stops and record each delivery milestone. |

## Engineering Highlights

### 1. Selecting a rider who can carry the parcel

I built a dispatch workflow that checks vehicle availability, remaining carrying capacity and distance to pickup. For example, if a rider already has two active parcels, their combined weight counts toward the vehicle’s load before the system considers another assignment.

FleetX then ranks eligible riders by proximity, workload and delivery performance. Express parcels give proximity more weight. Dispatchers can review the ranking and see why a rider was excluded before assigning the parcel.

[View dispatch logic](backend/src/controllers/smartDispatchController.js)

### 2. Comparing delivery routes using road distance

I used OSRM road distances to compare a rider’s original stop order with a proposed route. The planner respects pickup-before-drop-off order and keeps the original route whenever the candidate offers no distance saving. The dashboard shows the stop sequence, estimated travel time and distance saved for that trip.

[View route planning service](backend/src/services/routeOptimizationService.js)

### 3. Keeping delivery updates and notifications in sync

A rider moves each assigned parcel through **Confirmed → Picked up → Out for delivery → Delivered**.

I implemented checks for both rider ownership and the parcel’s expected status. If the same update is submitted twice, the second request receives a conflict response. An accepted status change and its customer notification are saved in one database transaction.

[View delivery workflow](backend/src/controllers/deliveryWorkflowController.js)

## Explore the Code

| File | What it shows |
| --- | --- |
| [Database schema](backend/prisma/schema.prisma) | Relationships between users, rider profiles, vehicles, deliveries and notifications. |
| [Frontend routes](frontend/src/routes/AppRoutes.jsx) | The screens available to each role and how access is controlled. |
| [Rider location sharing](frontend/src/features/rider/components/RiderLocationSharing.jsx) | How the rider’s browser supplies location updates for tracking. |
| [Reporting service](backend/src/services/adminReportsService.js) | How delivery records are aggregated for admin reports. |

## Run Locally

### 1. Configure the database

Install Node.js 22 LTS, npm and PostgreSQL. Create a PostgreSQL database named `fleetx`, then create `backend/.env` with your local credentials.

```dotenv
DATABASE_URL="postgresql://YOUR_USER:YOUR_PASSWORD@localhost:5432/fleetx"
JWT_SECRET="replace-with-a-long-random-local-secret"
PORT=5000
```

Keep `backend/.env` out of version control.

### 2. Start the backend

From the project root, run these commands to install dependencies, apply the database migrations, create the local administrator account and start the API.

```bash
cd backend
npm ci
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
npm run dev
```

The local administrator sign-in details are defined in the [seed script](backend/prisma/seed.js).

### 3. Start the frontend

Open a second terminal in the project root.

```bash
cd frontend
npm ci
npm run dev
```

Open the local URL printed by Vite. The development server forwards API requests to port `5000`. Route comparisons require a reachable OSRM server, and riders must grant browser location permission to share their position.

## Try a Complete Delivery

1. **Customer** — Register and book a parcel with pickup and drop-off locations.
2. **Admin** — Set up a rider and a vehicle with enough capacity for the parcel.
3. **Rider** — Enable location sharing near the pickup point.
4. **Admin** — Open **Smart Dispatch**, review rider eligibility and assign the parcel.
5. **Rider and customer** — Advance the parcel through pickup and delivery in the rider workspace, then open customer tracking to see the updated status and notification.