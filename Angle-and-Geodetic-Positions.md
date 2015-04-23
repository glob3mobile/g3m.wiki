#### Angle
Represents an angle in radians and degrees:

Angle::Angle(const double degrees, const double radians);
static Angle fromDegrees(double degrees);
static Angle fromRadians(double radians);
static Angle fromDegreesMinutes(double degrees,
                                  double minutes);
ex:
Angle a = Angle(180, PI);
OR
Angle a = Angle::fromDegrees(180);
OR
Angle a = Angle::fromRadians(180);

## Geodetic2D

Represents a 2-dimensional coordinate on the globe (latitude and longitude, no height)

Geodetic2D(const Angle& latitude, const Angle& longitude);  
static Geodetic2D fromDegrees(double lat, double lon); //where latitude and longitude are in degrees
static Geodetic2D fromRadians(double lat, double lon); //where latitude and longitude are in radians

ex:
Geodetic2D g = Geodetic2D::fromDegrees(0, 90);
OR
Geodetic2D g = Geodetic2D::fromRadians(0, PI/4);


## Geodetic3D

Represents a 2-dimensional coordinate on the globe (latitude and longitude, height in meters)

Geodetic2D(const Angle& latitude, const Angle& longitude, double height); //height is in meters  
static Geodetic2D fromDegrees(double lat, double lon, double height); //where latitude and longitude are in degrees, height in meters
static Geodetic2D fromRadians(double lat, double lon, double height); //where latitude and longitude are in radians, height in meters

ex:
Geodetic2D g = Geodetic2D::fromDegrees(0, 90, 1000);
OR
Geodetic2D g = Geodetic2D::fromRadians(0, PI/4, 1000);

