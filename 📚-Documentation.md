### Import HttpClientModule
<details>
<summary>Expand</summary>
To make a HTTP Get request, we need to make use of the [HttpClientModule](https://angular.io/api/common/http/HttpClientModule), which is part of the package @angular/common/http. Open the app.module.ts and import it.

You must also include it in the the imports array as shown below.
```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HeaderComponent } from './components/header/header.component';
import { FooterComponent } from './components/footer/footer.component';
import { HomeComponent } from './components/home/home.component';
import { NotificationComponent } from './components/notification/notification.component';
import { PlantManagemnetComponent } from './components/plant-managemnet/plant-managemnet.component';
import { CategoryManagementComponent } from './components/category-management/category-management.component';
import { SensorManagementComponent } from './components/sensor-management/sensor-management.component';
import { SettingsComponent } from './components/settings/settings.component';
import { DropdownComponent } from './components/molecules/dropdown/dropdown.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatSelectModule } from '@angular/material/select'
import { MatFormFieldModule } from '@angular/material/form-field'
import { MatInputModule } from '@angular/material/input';
import { MangementFormComponent } from './components/mangement-form/mangement-form.component';
import { ManagementTableComponent } from './components/management-table/management-table.component';
import {MatTableModule} from "@angular/material/table";
import { HttpClientModule } from '@angular/common/http';
import {GitHubService} from "./components/management-table/api.service";



@NgModule({
  declarations: [
    AppComponent,
    HeaderComponent,
    FooterComponent,
    HomeComponent,
    NotificationComponent,
    PlantManagemnetComponent,
    CategoryManagementComponent,
    SensorManagementComponent,
    SettingsComponent,
    DropdownComponent,
    MangementFormComponent,
    ManagementTableComponent
  ],
  imports: [
    BrowserModule,
    HttpClientModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    FormsModule,
    ReactiveFormsModule,
    MatInputModule,
    MatFormFieldModule,
    MatSelectModule,
    MatTableModule
  ],
  providers: [GitHubService],
  bootstrap: [AppComponent]
})

export class AppModule { }
```
## Model
Create the file repos.ts and add the following code. This is a simplified model for the GitHub repository, represents the structure of the values from the request that you want to filter.
```typescript
export class repos {
  id: string | undefined;
  name: string | undefined;
  html_url: string| undefined;
  description: string | undefined;
}
```
## HTTP GET Service
Create a new file github.service.ts and copy the following code. The line "return this.http.get(this.baseURL + 'users/' + userName + '/repos')" builds our request url we're referring to. 
```typescript
import { Injectable } from '@angular/core';

import { HttpClient, HttpParams, HttpHeaders } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { map, catchError} from 'rxjs/operators';

import { repos } from './repos';

@Injectable()
export class GitHubService {

  baseURL: string = "https://api.github.com/";

  constructor(private http: HttpClient) {
  }

  getRepos(userName: string): Observable<any> {
    return this.http.get(this.baseURL + 'users/' + userName + '/repos')
  }

}
```
## Component
The following is the code from management-table.component.ts
```typescript
export class ManagementTableComponent implements OnInit {

  displayedColumns: string[] = ['name', 'description', 'categories', 'sensors'];
  dataSource = repos;

  userName: string = "Kitt3120";
  repos: string[] = [];

 
  errorMessage: string | undefined;


  constructor(private githubService: GitHubService) {
  }

  // constructor() {
  // }
  public getRepos() {
    this.errorMessage = "";
    this.githubService.getRepos(this.userName)
      .subscribe(
        (response) => {                           //next() callback
          console.log('response received')
          this.repos = response;
        },
        (error) => {                              //error() callback
          console.error('Request failed with error')
          this.errorMessage = error;
          this.loading = false;
        },
        () => {                                   //complete() callback
          console.error('Request completed')      
          this.loading = false;
        })
  }

  ngOnInit(): void {
    this.getRepos()
  }

}
```
## View
Here we're looping threw the datasource 'repos' and displaying it in our table.
```html
<table mat-table [dataSource]="repos" class="mat-elevation-z8">


  <!-- Id Column -->
  <ng-container matColumnDef="name">
    <th mat-header-cell *matHeaderCellDef> Id </th>
    <td mat-cell *matCellDef="let element"> {{element.id}} </td>
  </ng-container>

  <!-- Name Column -->
  <ng-container matColumnDef="description">
    <th mat-header-cell *matHeaderCellDef> Name </th>
    <td mat-cell *matCellDef="let element"> {{element.name}} </td>
  </ng-container>

  <!-- Html_url Column -->
  <ng-container matColumnDef="categories">
    <th mat-header-cell *matHeaderCellDef> URL </th>
    <td mat-cell *matCellDef="let element"> {{element.html_url}} </td>
  </ng-container>

  <!-- Description Column -->
  <ng-container matColumnDef="sensors">
    <th mat-header-cell *matHeaderCellDef> Description </th>
    <td mat-cell *matCellDef="let element"> {{element.description}} </td>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
  <tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>
```

## Adding Component to final View
In the last step we're addind our app-management-table component to our management-components.
```html
<div class="grid-cols-1">
  <app-mangement-form
      [visibility]="'visible'"
      [menuetype]="'Plant'"
    >
  </app-mangement-form>
  <app-management-table>
  </app-management-table>

</div>
```
</details>

***

### Sensor Structure
<details>
  <summary>Expand</summary>

  ```
  * long console output here
  ```
</details>