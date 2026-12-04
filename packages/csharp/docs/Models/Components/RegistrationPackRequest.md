# RegistrationPackRequest

A registration pack defining the registration type capacity allocations for an exhibitor at an event.


## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `Event`                                                             | [Event5](../../Models/Components/Event5.md)                         | :heavy_check_mark:                                                  | Associated event.                                                   |
| `Exhibitor`                                                         | [Models.Components.Exhibitor](../../Models/Components/Exhibitor.md) | :heavy_check_mark:                                                  | Associated exhibitor.                                               |
| `Capacities`                                                        | List<[Capacity](../../Models/Components/Capacity.md)>               | :heavy_check_mark:                                                  | List of the capacities of the registration pack.                    |