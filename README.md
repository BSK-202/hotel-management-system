# Hotel Inventory App

An Angular learning project for displaying and exploring hotel room inventory.

## Features

- Room availability summary (total, available and booked rooms).
- Room listing with type, amenities, price, check-in/out and rating.
- Room selection and toggling the inventory view.
- Parent-child component communication using Angular inputs and outputs.

The current version uses local sample data; it does not implement a reservation backend.

## Tech stack

Angular 21 · TypeScript · Bootstrap · RxJS · Vitest

## Getting started

Install a Node.js version compatible with Angular 21, then run:

```bash
git clone https://github.com/BSK-202/hotel-management-system.git
cd hotel-management-system
npm ci
npm start
```

Open [http://localhost:4200](http://localhost:4200).

## Development

```bash
npm run build
npm test
```

The source resides in `src/app`, with room models and components under `src/app/components/rooms`.

## Status

Frontend prototype for practicing Angular component design, data binding and event handling.
