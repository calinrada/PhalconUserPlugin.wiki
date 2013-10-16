```html 
   <div class="form-group">
        <label class="col-lg-3 control-label">{{ t._('Home location') }}</label>
        <div class="col-lg-9">
            <input type="text" id="home_location" name="home_location" value="{{ location.home.name }}" class="form-control" placeholder="{{ t._('Home location') }}">
            <input type="hidden" name="home_location_id" value="{{ location.home.id }}" id="home_location_id" >
        </div>
    </div>
    <div class="form-group">
        <label class="col-lg-3 control-label">{{ t._('Current location') }}</label>
        <div class="col-lg-9">
            <input type="text" id="current_location" name="current_location" value="{{ location.current.name }}" class="form-control" placeholder="{{ t._('Current location') }}">
            <input type="hidden" name="current_location_id" value="{{ location.current.id }}" id="current_location_id" >
        </div>
    </div>
```