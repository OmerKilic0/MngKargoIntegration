# MNG Kargo Integration

A Java client library for the **MNG Kargo** REST API. It handles authentication, order creation and cancellation, shipment queries, shipment tracking and barcode creation through typed request and response classes.

## Supported operations

All methods are on `MngClient`. Every call except `getToken` takes the JWT it returns.

| Area | Methods |
| --- | --- |
| Authentication | `getToken` |
| Orders | `createOrder`, `cancelOrder`, `getOrder` |
| Shipments | `getShipment`, `getShipmentByShipmentId`, `getShipmentByDate`, `getDeliveredShipment` |
| Tracking | `trackShipmentByReferenceId`, `trackShipmentByShipmentId` |
| Barcodes | `createBarcode` |

## Tech stack

- Java (Maven project, compiled for Java 1.7)
- OkHttp 3 for HTTP
- Jackson for JSON
- Lombok
- log4j
- JUnit for tests

## Configuration

Endpoint URLs and API credentials (`mng.client-id`, `mng.client-secret`, `mng.x-api-version`) are read from `MNG-Integration/src/main/resources/mng.properties`. You need your own MNG Kargo API account; put your credentials in that file and don't commit them.

## Usage

```java
MngClient client = new MngClient();

MngToken token = client.getToken("customerNumber", "password");
String jwt = token.getJwt();

List<TrackShipment> events = client.trackShipmentByReferenceId(jwt, "REFERENCE_ID");
```

`MngClientTest.java` has an example call for each operation, including how to build a `CreateOrderRequest`.

## Build

The Maven project is in the `MNG-Integration/` folder. The `pom.xml` targets Java 1.7, so use JDK 8–19 (JDK 20 and later can't compile for that target).

```bash
cd MNG-Integration
mvn clean install -DskipTests
```

## Project structure

```
MNG-Integration/src/main/java/tr/com/agem/mng/
├── controller/   # MngClient (API calls) and Config (properties loading)
├── requests/     # Order, recipient, piece and barcode request DTOs
└── responses/    # Token, order, shipment, tracking and barcode response DTOs
```
