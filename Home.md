Welcome to the Hids-Mobile-Training wiki!

Mohamad syazwan bin zoo

[Ionic Documentation](https://ionicframework.com/docs/api/action-sheet)
[Ionic Icon](https://ionicframework.com/docs/v3/ionicons/)

ion-button routerLink="/search" >CARIAN</ion-button>

ion-content {
    color: #fff !important;
  --background: url("../../assets/imgs/bg.png") 0 0/100% 100% no-repeat;
  }


    <ion-back-button defaultHref="/tabs/tab1"></ion-back-button>

<form>
<div>
    <ion-input type="text" placeholder="SUMBER"></ion-input>

<ion-list>
                   <ion-item id="rounded">
                <ion-label fixed id="date-right">{{ hids.labels[6]}}</ion-label>
                <ion-datetime displayFormat="DD/MM/YYYY" pickerFormat="DD MMMM YYYY" placeholder="" min="1400" required="required" [(ngModel)]="start" [dayNames]="hids.dayNames" [monthNames]="hids.monthNames" [doneText]="hids.labels[20]" [cancelText]="hids.labels[21]"></ion-datetime>
            </ion-item>
        
            <ion-item id="rounded">
                <ion-label fixed id="date-right">{{ hids.labels[7]}}</ion-label>
                <ion-datetime displayFormat="DD/MM/YYYY" pickerFormat="DD MMMM YYYY" placeholder="" min="1400" required="required" [(ngModel)]="end" [dayNames]="hids.dayNames" [monthNames]="hids.monthNames" [doneText]="hids.labels[20]" [cancelText]="hids.labels[21]" ></ion-datetime>
            </ion-item>
              
          </ion-list>
</div>
</form>

css

ion-input{
    --color: rgb(22, 21, 21);
    --background: #f8f6f6; 
    width: 100%;
    height: 70%;
    padding: 2px 20px !important;
    margin: 6px 0 !important;
    display: inline-block;
    border-radius: 4px;
}
#rounded {
  width: 100%;
  margin-bottom: 10px;
  border: 5px solid rgba(53, 46, 46, 0.5);
}





 