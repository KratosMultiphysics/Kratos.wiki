## Overview

As stated in the the beginning of the tutorial, our application must contain:

* Elements, which will define the stiffness matrix of our problem (only LHS, since there are no thermal loads that affect the whole element) and
* Conditions: Our puntual heat loads (applied node wise)
* Note that we'll have to create a new variable POINT_HEAT_SOURCE that is not inside the _Kratos_'s kernel. To do so we have to define, create and register it as shown in the files below. 

In the main files of our application: purediffusion_application.cpp and purediffusion.h we will have to include the code describing our element and condition and tell _Kratos_ how to use it. The original files created in the previous section require some minor modifications, shown in bold in the code shown below: 

## Header file: pure_diffusion_application.h

~~~c
//    |  /           |
//    ' /   __| _` | __|  _ \   __|
//    . \  |   (   | |   (   |\__ \.
//   _|\_\_|  \__,_|\__|\___/ ____/
//                   Multi-Physics
//
//  License:		 BSD License
//                   Kratos default license: Kratos/license.txt
//
//  Main authors:    YOUR_NAME_HERE
//

#if !defined(KRATOS_PURE_DIFFUSION_APPLICATION_H_INCLUDED )
#define  KRATOS_PURE_DIFFUSION_APPLICATION_H_INCLUDED

// System includes
#include <string>
#include <iostream> 

// External includes:none in this case 

// Project includes
#include "includes/define.h"
#include "includes/ublas_interface.h"
#include "includes/kratos_application.h"
#include "includes/variables.h"
#include "includes/condition.h"         // We'll also need conditions for the point heat loads

// Application includes
#include "pure_diffusion_application_variables.h"  // Including our custom variables
#include "custom_elements/poisson_2d.h"            // Including the file for the element
#include "custom_conditions/pointsource.h"         // Including the file for the condition


namespace Kratos
{

 
	///@name Kratos Globals

	///@{ 

	class KratosPureDiffusionApplication : public KratosApplication
	{
	public:

		/// Pointer definition of KratosPureDiffusionApplication
		KRATOS_CLASS_POINTER_DEFINITION(KratosPureDiffusionApplication);

		/// Default constructor.
		KratosPureDiffusionApplication();

		/// Destructor.
		virtual ~KratosPureDiffusionApplication(){} 

		virtual void Register();

		/// Turn back information as a string.
		virtual std::string Info() const
		{
			return "KratosPureDiffusionApplication";
		}

		/// Print information about this object.
		virtual void PrintInfo(std::ostream& rOStream) const
		{
			rOStream << Info();
			PrintData(rOStream);
		}

		///// Print object's data.
      		virtual void PrintData(std::ostream& rOStream) const
      		{
      			KRATOS_WATCH("in my application");
     		 	KRATOS_WATCH(KratosComponents<VariableData>::GetComponents().size() );
			rOStream << "Variables:" << std::endl;
			KratosComponents<VariableData>().PrintData(rOStream);
			rOStream << std::endl;
			rOStream << "Elements:" << std::endl;
			KratosComponents<Element>().PrintData(rOStream);
			rOStream << std::endl;
			rOStream << "Conditions:" << std::endl;
			KratosComponents<Condition>().PrintData(rOStream);
      		}	


	protected:


	private:

 		const Poisson2D  mPoisson2D;     // Here is our element.
		const PointSource  mPointSource; // and our condition

		/// Assignment operator.
		KratosPureDiffusionApplication& operator=(KratosPureDiffusionApplication  const& rOther);

		/// Copy constructor.
		KratosPureDiffusionApplication(KratosPureDiffusionApplication const& rOther);

	}; // Class KratosPureDiffusionApplication 

}  // namespace Kratos.

#endif // KRATOS_PURE_DIFFUSION_APPLICATION_H_INCLUDED  defined
~~~

## Source file: pure_diffusion_application.cpp 

~~~c
//    |  /           |
//    ' /   __| _` | __|  _ \   __|
//    . \  |   (   | |   (   |\__ \.
//   _|\_\_|  \__,_|\__|\___/ ____/
//                   Multi-Physics
//
//  License:		 BSD License
//                   Kratos default license: Kratos/license.txt
//
//  Main authors:    YOUR_NAME_HERE
//

// Project includes
#include "includes/define.h"
#include "geometries/triangle_2d_3.h"
#include "geometries/point_2d.h" 
#include "geometries/line_2d.h"
#include "pure_diffusion_application.h"


namespace Kratos
{

 	KratosPureDiffusionApplication::KratosPureDiffusionApplication(): // Constructor of the class. Do not forget to add the ":" 
		mPoisson2D    ( 0, Element::GeometryType::Pointer( new Triangle2D3<Node<3> >( Element::GeometryType::PointsArrayType (3) ) ) ),
		mPointSource ( 0, Element::GeometryType::Pointer( new Point2D <Node<3>     >( Element::GeometryType::PointsArrayType (1) ) ) )
	{}
 	
	void KratosPureDiffusionApplication::Register()
	{
		// Calling base class register to register Kratos components
		KratosApplication::Register();
		std::cout << "Initializing KratosPureDiffusionApplication... " << std::endl;

		// Registering variables
		KRATOS_REGISTER_VARIABLE(  POINT_HEAT_SOURCE )

		// Registering elements and conditions here
		KRATOS_REGISTER_ELEMENT("Poisson2D", mPoisson2D)
		KRATOS_REGISTER_CONDITION( "PointSource", mPointSource )
	}

}  // namespace Kratos
~~~

## Variables files
We only need to create `POINT_HEAT_SOURCE` variable since the other variables needed in this app are already included in the kernel  (`CONDUCTIVITY` and `TEMPERATURE`)

### Header file: pure_diffusion_application_variables.h
~~~c
//    |  /           |
//    ' /   __| _` | __|  _ \   __|
//    . \  |   (   | |   (   |\__ `
//   _|\_\_|  \__,_|\__|\___/ ____/
//                   Multi-Physics
//
//  License:         BSD License
//                   Kratos default license: Kratos/license.txt
//
//  Main authors:    YOUR_NAME_HERE
//

#if !defined(KRATOS_PURE_DIFFUSION_APPLICATION_VARIABLES_H_INCLUDED )
#define  KRATOS_PURE_DIFFUSION_APPLICATION_VARIABLES_H_INCLUDED

// System includes

// External includes

// Project includes
#include "includes/define.h"
#include "includes/kratos_application.h"
#include "includes/variables.h"

namespace Kratos
{
    // Custom variables
    KRATOS_DEFINE_APPLICATION_VARIABLE( PURE_DIFFUSION_APPLICATION, double, POINT_HEAT_SOURCE )
}  // namespace Kratos

#endif	// KRATOS_PURE_DIFFUSION_APPLICATION_VARIABLES_H_INCLUDED
~~~

### Source file: pure_diffusion_application_variables.cpp
~~~c
//    |  /           |
//    ' /   __| _` | __|  _ \   __|
//    . \  |   (   | |   (   |\__ `
//   _|\_\_|  \__,_|\__|\___/ ____/
//                   Multi-Physics
//
//  License:         BSD License
//                   Kratos default license: kratos/license.txt
//
//  Main authors:    YOUR_NAME_HERE
//

#include "pure_diffusion_application_variables.h"

namespace Kratos
{
    // Custom variables
    KRATOS_CREATE_VARIABLE( double, POINT_HEAT_SOURCE )
}  // namespace Kratos
~~~

## CMakeLists.txt

Finally, you'll have to add the new sources to the cmake file (only the .cpp are needed) 

~~~sh
${CMAKE_CURRENT_SOURCE_DIR}/custom_elements/poisson_2d.cpp
${CMAKE_CURRENT_SOURCE_DIR}/custom_conditions/pointsource.cpp
~~~